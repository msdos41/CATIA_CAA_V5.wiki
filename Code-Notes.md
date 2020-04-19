```cpp
void GetCurrentObject(CATISpecObject_var &spSpecObjPart)
{
	CATFrmEditor *pFrmEditor = CATFrmEditor::GetCurrentEditor();
	if (pFrmEditor == NULL)
	{
		return ;
	}
	CATDocument *pDoc = pFrmEditor->GetDocument();
	if(NULL==pDoc)
	{
		return ;
	}
	CATInit * piInitOnDoc = NULL;
	HRESULT rc = pDoc->QueryInterface(IID_CATInit, (void**)&piInitOnDoc);
	if(SUCCEEDED(rc)&&piInitOnDoc!=NULL) 
	{
		CATIPrtContainer *piPrtContainerOnRoot =NULL;
		piPrtContainerOnRoot =(CATIPrtContainer*)piInitOnDoc->GetRootContainer("CATIPrtContainer");
		if (piPrtContainerOnRoot != NULL)
		{
			spSpecObjPart = piPrtContainerOnRoot->GetPart() ;
			piPrtContainerOnRoot->Release();
			piPrtContainerOnRoot = NULL;
		}
		piInitOnDoc->Release();
		piInitOnDoc=NULL;

	}
}
```
```cpp
CATBoolean GetViewComponents(CATIDftView*ipiMainDftView,CATISpecObject_var ispRefObject,CATISpecObject_var &ospDrwObject)
{
	HRESULT rc=E_FAIL;

	if (ipiMainDftView==NULL||ispRefObject==NULL_var)
	{
		cout<<"GetActiveView Failed"<<endl;
		return FALSE;
	}

	IUnknown*piGenView=NULL;
	rc=ipiMainDftView->GetApplicativeExtension(IID_CATIDftGenView,&piGenView);
	if(FAILED(rc)||piGenView==NULL)
	{
		cout<<"failed in Getting GetApplicativeExtension"<<endl;
		return FALSE;
	}

	CATIDftGenGeomAccess* piGenGeomAccess = NULL;
	rc=piGenView->QueryInterface(IID_CATIDftGenGeomAccess, (void**) & piGenGeomAccess);
	if(FAILED(rc)||piGenGeomAccess==NULL)
	{
		cout<<"failed in Getting CATIDftGenGeomAccess"<<endl;
		return FALSE;
	}

	//////////////////读取工程图元素///////////////////////////////////////
	CATIUnknownList* pieleList=NULL;
	rc=piGenGeomAccess->GetAllGeneratedItems(IID_CATIDftGenGeom, &pieleList);
	if (FAILED(rc)||pieleList==NULL)
	{
		cout<<"GetAllGeneratedItems Failed"<<endl;
		return FALSE;
	}


	unsigned int elenum;
	pieleList->Count(&elenum);

	for(int i=0;i<elenum;i++)
	{
		IUnknown* ptitem0=NULL;
		pieleList->Item(i, &ptitem0);
		if (NULL==ptitem0)
			continue;

		CATIDftGenGeom* piptGenGeom0=NULL;
		ptitem0->QueryInterface(IID_CATIDftGenGeom, (void**)&piptGenGeom0);
		if (NULL==piptGenGeom0)
		{
			cout<<"Get CATIDftGenGeom Failed"<<endl;
			continue;
		}

		CATISpecObject_var spDrwObject=NULL_var;
		piptGenGeom0->QueryInterface(IID_CATISpecObject, (void**)&spDrwObject);
		if (spDrwObject==NULL_var)
			continue;

		//三维对象的body,不是选择对象
		CATBody* piDrwBody=NULL;
		rc=piptGenGeom0-> GetBody( &piDrwBody);  
		if (piDrwBody==NULL)
			continue;

		CATBody_var spDrwBody=piDrwBody;
		if (spDrwBody==NULL_var)
			continue;

		//选择三维对象的cell
		CATLISTP(CATCell)* ptcell0=NULL;
		piptGenGeom0-> GetGeometryOfOrigin(&ptcell0) ;
		if (ptcell0==NULL||ptcell0->Size()==0)
			continue;

		int sizeGeom=ptcell0->Size();
		//cout<<"sizeGeom:"<<sizeGeom<<endl;

		for (int j=1;j<=sizeGeom;j++)
		{
			CATIBRepAccess_var  spBreAcess= CATBRepDecodeCellInBody((*ptcell0)[j],spDrwBody);
			if (spBreAcess==NULL_var)
				continue;

			int demension=spBreAcess->GetDimension( ) ;
			//cout<<"demension:"<<demension<<endl;
			//if (mode!=demension)
			//	continue;

			CATISpecObject_var spobject=spBreAcess->GetInitialFeature(); 
			if (spobject==NULL_var)
				continue;

			if (spobject->IsEqual(ispRefObject))
			{
				ospDrwObject=spDrwObject;
				//cout<<"find View feature Components"<<endl;
				break;
			}

		}

		if (ospDrwObject!=NULL_var)
		{
			break;
		}

	}

	return TRUE;
}
```

```cpp
CATPathElement* WSHCmdUtil::ExtractPathElement( CATBaseUnknown* ipObject )
{

	HRESULT rc = S_OK;
	CATPathElement* pPathElement = NULL;
	do {
		if( !ipObject ) {
			break;
		}
		CATIBuildPath* pBuildPath = NULL;
		{
			rc = ipObject->QueryInterface(
				IID_CATIBuildPath,
				(void**)&pBuildPath);
			if(FAILED(rc)){
				break;
			}
		}

		CATPathElement activePath = CATFrmEditor::GetCurrentEditor()->GetUIActiveObject();
		rc = pBuildPath->ExtractPathElement(&activePath,&pPathElement);
		{
			if(!!pBuildPath){
				pBuildPath->Release();
				pBuildPath = NULL;
			}
			if(FAILED(rc) || !pPathElement){
				break;
			}
		}

	} while(0);

	if(FAILED(rc)){
		pPathElement = NULL;
	}

	return pPathElement;
}
```

```cpp
void YFJCKBEJoinGeneraClass::GetMinDistance(CATISpecObject_var spiSpec1,
					    CATISpecObject_var spiSpec2,
					    CATMathPoint &ioMathPoint1,
					    CATMathPoint &ioMathPoint2,
					    double &minDistance,
					    CATBoolean &oissucess)
{
	CATTry 
	{
		CATIMeasurableInContext_var spMeasurableInContext1 = spiSpec1;
		CATIMeasurableInContext_var spMeasurableInContext2 = spiSpec2;
		CATIMeasurable_var spMeasurable2 = spiSpec2;
		if (spMeasurableInContext1 == NULL_var) return ;
		if (spMeasurableInContext2 == NULL_var) return ;
		if (spMeasurable2 == NULL_var) return ;

		CATMathAxis ioAxis;
		double oMinDis = 9999.0;
		spMeasurableInContext2->GetAxisSystemFromMeasurable(ioAxis);
		spMeasurableInContext1->MinimumDistance(spMeasurable2,ioAxis,oMinDis,ioMathPoint1,ioMathPoint2);
		minDistance = oMinDis;
		oissucess=TRUE;
	}
	CATCatch(CATError , pError)
	{
		return ;
	}
	CATEndTry
}
```