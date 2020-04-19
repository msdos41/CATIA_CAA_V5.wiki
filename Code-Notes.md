##CATIA CAA V5 Reference Codes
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
//测量距离相关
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
```cpp
//创建Geo set相关 geoset 几何图形集
void Panel::CreateGeometricalSetBoj()
{
	HRESULT hr;
	CATDocument *pDoc = NULL;
	CATFrmEditor *pEditor =CATFrmEditor::GetCurrentEditor();//获取当前的编辑器
	CATILinkableObject *pLinkable = NULL;
	hr = pEditor->GetUIActiveObject().Search(IID_CATILinkableObject , (void**)&pLinkable);
	pDoc = pLinkable->GetDocument();
	if (NULL == pDoc)
	{
		MessageBox(NULL , _T("pdoc空指针!") ,_T("警告" ), MB_OK);
		return;
	}
	CATIContainerOfDocument_var spConODocs = pDoc;
	CATIContainer *_pContainer = NULL;


	hr = spConODocs->GetSpecContainer(_pContainer);
	if (NULL == _pContainer)
	{
		MessageBox(NULL , _T("_pContainer空指针!") ,_T("警告" ), MB_OK);
		return;
	}
	CATIGSMFactory_var spGSMFactory = NULL_var;
	spGSMFactory = _pContainer;
	CATIContainer_var spContainer= _pContainer;
	CATIPrtContainer_var    spPartCont  = spContainer;
	CATIPrtPart_var pIPrtPart = spPartCont->GetPart();


	//CATIContainer_var spContainer = pISpecOnPart->GetFeatContainer();  
	CATIMechanicalRootFactory * pMechanicalRootFactory = NULL;
	hr = _pContainer->QueryInterface( IID_CATIMechanicalRootFactory , ( void**)& pMechanicalRootFactory );

	if ( SUCCEEDED(hr) )
	{
		CATISpecObject_var spiSpecOnGSMTool ;
		hr = pMechanicalRootFactory->CreateGeometricalSet("Flutes",pIPrtPart,spiSpecOnGSMTool);
	}
} 
```

```cpp
//提取实体表面曲面 CATLISTV(CATISpecObject_var) 
CAAUserTools::CreateExtractFace(CATLISTV(CATISpecObject_var) &iObjectSolid) 
{ 
	CATISpecObject_var spSpecTmp ; 
	CATLISTV(CATISpecObject_var) returnElement ; 
	if(NULL != _pFact) 
	{ 
		CATIGSMExtractSolide_var spFace ; 
		int size = iObjectSolid.Size(); 
		for(int i=1; i<=size; i++) 
		{ //判断面类型 
			CATUnicodeString name= iObjectSolid[i]->GetType( ); 
			if(name!="GSMMultiExtract"&&name!="GSMExtract") 
			{ 
				spFace = _pFact->CreateExtractSolide(iObjectSolid[i]);
			}
			spSpecTmp = spFace; 
			returnElement.Append(spFace); 
			InsertInProceduralView(spSpecTmp); 
			// Update ObjectUpdate(spSpecTmp); 
			Show_Hide_Element(spSpecTmp); } 
			if(name=="GSMMultiExtract"||name=="GSMExtract"||name=="GSMBiDim") 
			{ 
				returnElement.Append(iObjectSolid[i]); 
			}

		} 
	} 
	return returnElement; 
} 

//提取实体表面 CATISpecObject_var 
CAAUserTools::CreateSingleExtract(CATISpecObject_var &iObjectSolid,const CATIGSMExtractSolidePropag iType ) 
{ 
	CATISpecObject_var spSpecTmp ; 
	if(NULL != _pFact)
	{ 
		CATIGSMExtractSolide_var spFace ;
		//判断面类型 
		CATUnicodeString name= iObjectSolid->GetType( ); 
		if(name!="GSMMultiExtract"&&name!="GSMExtract") 
		{ 
			spFace = _pFact->CreateExtractSolide(iObjectSolid,iType); 
		}
		spSpecTmp = spFace;
		InsertInProceduralView(spSpecTmp); 
		// Update ObjectUpdate(spSpecTmp); 
		Show_Hide_Element(spSpecTmp); 
		if(name=="GSMMultiExtract"||name=="GSMExtract") 
		{ 
			spSpecTmp = iObjectSolid; 
		}
	} 
	return spSpecTmp; 
}
```
```cpp
	CATFrmEditor *pEditor = CATFrmEditor::GetCurrentEditor();

	CATPathElement activePath = pEditor->GetUIActiveObject();
	CATIProduct *activeProduct = (CATIProduct *)
		activePath.SearchObject(CATIProduct::ClassName());
	if (NULL == activeProduct) return;
	//
	// Query its PersistencyMode
	//
	CATIProduct_var spRefProd = activeProduct->GetReferenceProduct();
	activeProduct->Release();
	activeProduct = NULL;
	if (NULL_var == spRefProd) return;
	CATILinkableObject_var spLink(spRefProd);
	if (NULL_var == spLink) return;
```
```cpp
//出图相关
HRESULT SJDPulicMethodClass::CreateViewFromPlanInDrawingDoc(CATDocument *ipNewDoc, CATMathPlane ipiPlane, CATILinkableObject_var iLinkable,CATIView_var &spNewView,double &formatwidth,double &formatheight)
{
	HRESULT hr = E_FAIL;
	CATIDftViewMakeUp* piFrontViewMU = NULL;
	if (ipNewDoc)
	{
		// DRAWING STANDARD CREATION
		// ===============================
		// Gets the drawing feature using the CATIDftDocumentServices interface
		CATIDftDrawing *piDftDrawing = NULL;
		CATIDftDocumentServices *piDftDocServices = NULL;
		CATIContainer_var spDrwCont;
		CATIDrwFactory_var spDrwFact= NULL_var;
		if (SUCCEEDED(ipNewDoc->QueryInterface(IID_CATIDftDocumentServices, (void **)&piDftDocServices)))
		{
			piDftDocServices->GetDrawing(IID_CATIDftDrawing, (void **)&piDftDrawing);
			piDftDocServices->Release();
			piDftDocServices = NULL;
			if (piDftDrawing)
			{
				CATISpecObject *piDrawingSO=NULL;
				if (SUCCEEDED(piDftDrawing->QueryInterface(IID_CATISpecObject,(void **)&piDrawingSO)))
				{
					spDrwCont = piDrawingSO->GetFeatContainer();
					if (NULL_var != spDrwCont)
					{
						spDrwFact = spDrwCont;
					}
					//CATIDftView *piDftViewFrom3D = NULL;
					CATIDftSheet  *piDftNewSheet = NULL;
					//wchar_t *pSheetName= L"MyNewSheet";
					if (SUCCEEDED(piDftDrawing->GetActiveSheet(&piDftNewSheet)))
					{
						// ADDING A NEW VIEW TO THE NEW SHEET
						// ========================================
						// Create a view with Make Up
						// Gets the view from the MakeUp

						//get current formatname
						CATISpecObject *obj;
						CATISpecAttrAccess *att;

						//CATISpecObject_var var = piDftNewSheet;
						piDftNewSheet->QueryInterface(IID_CATISpecAttrAccess, (void**) &att);
						if (att == NULL) return FALSE;

						obj = att->GetSpecObject("FormatSheet");
						att->Release();
						att = NULL;
						obj->QueryInterface(IID_CATISpecAttrAccess, (void**) &att);
						CATUnicodeString ourFormat = att->GetString("FormatName");
						att->Release();
						att = NULL;

						//get current formatsize
						formatwidth =0.0;
						formatheight =0.0;
						CATIDftDrawingFormats *piDftFormats = NULL;
						CATUnicodeString myFormatName;
						CATIDftFormat_var spFormat;
						if (SUCCEEDED(piDftDrawing->QueryInterface(IID_CATIDftDrawingFormats,(void **)&piDftFormats)))
						{
							CATLISTV(CATISpecObject_var) spListFormat;
							if (SUCCEEDED(piDftFormats->GetAvailableFormats(spListFormat)))
							{
								int nbformats= spListFormat.Size();
								// Gets the format in the list.
								if (nbformats >= 1)
								{
									for (int i=1;i<=nbformats;i++)
									{
										spFormat = spListFormat[i];
										if (FAILED(spFormat->GetFormatName(myFormatName)))
										{
											// Memory clean.
											piDftFormats->Release();
											piDftFormats=NULL;
											piDftDrawing->Release();
											piDftDrawing=NULL;

										}
										else
										{
											//cout<<"myFormatName:"<<myFormatName<<endl;
											if ((ourFormat.Compare(myFormatName))==2)
											{
												break;
											}
										}
									}
									spFormat->GetFormatHeight(formatheight);
									spFormat->GetFormatWidth(formatwidth);
									formatwidth = formatwidth - 150.0;
									cout<<"width:"<<formatwidth<<endl;
									cout<<"height:"<<formatheight<<endl;
								}
							}
							piDftFormats->Release();
							piDftFormats=NULL;
						}
						//创建视图
						for (int i=1;i<=1;i++)
						{
							Create2DView(spDrwFact, piDftNewSheet, piFrontViewMU, ipiPlane,iLinkable,i,formatheight,formatwidth,spNewView);
						}

						//wchar_t* iName  = L"TableView";
						//Create2DTableView(spDrwFact, piDftNewSheet, piFrontViewMU, 1, formatheight/2,formatwidth/2, iName);

						piDftNewSheet->Release();
						piDftNewSheet=NULL;
					}
				}
				piDrawingSO->Release();
				piDrawingSO=NULL;
			}
		}
	}

	return TRUE;
}

void SJDPulicMethodClass::Create2DView(CATIDrwFactory_var spDrwFact, CATIDftSheet* piDftNewSheet, CATIDftViewMakeUp* piFrontViewMU, CATMathPlane ipPlane,CATILinkableObject_var iLinkable,int ViewType,double iformatheight,double iformatwideth,CATIView_var &spNewView)
{
	cout<<"** Create 2D View"<<endl;
	HRESULT rc = S_OK;
	CATMathPlane mathPlane;
	CATIDftViewMakeUp* piNewViewMU = NULL;
	double viewAngle = 0.0;
	if(spDrwFact!=NULL_var && SUCCEEDED(spDrwFact -> CreateViewWithMakeUp(IID_CATIDftViewMakeUp, (void **)&piNewViewMU)))
	{
		if (piNewViewMU!=NULL)
		{
			CATIView  *piNewView = NULL;
			if (SUCCEEDED(piNewViewMU->GetView(&piNewView)))
			{
				if (piNewView!=NULL)
				{
					switch(ViewType)
					{
					case 1:
						{
							//FrontView for Interactive view
							piNewView->SetViewType(FrontView);
							piNewView->SetDoc(iLinkable);
							CATIGenerSpec_var spGenerSpec = piNewView->GetGenerSpec();
							if(spGenerSpec!=NULL_var)
							{
								spGenerSpec->SetProjPlane(ipPlane);
								spGenerSpec->Set3DPointExtractionMode(0);
								//spGenerSpec->SetWireframeExtractionMode(2);
								CATISpecObject_var(spGenerSpec)->Update();
							}
							SetViewProperty(piNewView);
							//Add the view to the sheet
							if (piDftNewSheet!=NULL)
								piDftNewSheet->AddView(piNewViewMU);
							//Update View
							piNewView->Update(NULL_var);
							//Set View Position
							cout<<"#1 The View Position: "<<iformatwideth/2<<"--------"<<iformatheight/2<<endl;
							double iScale = 1.0/5.0;
							piNewViewMU->SetScale(iScale);
							//piNewViewMU->SetAxisData(0,580);
							//piNewViewMU->SetAxisVisibility(TRUE);

							//piNewViewMU->GetAngle(&viewAngle);
							piFrontViewMU = piNewViewMU;

							break;
						}
					case 2:
						{
							piNewView->SetViewType(TopView);
							piNewView->SetDoc(iLinkable);
							CATMathPoint Origin;
							CATMathVector NormalVector;
							CATMathVector FirstVector;
							CATMathVector SecondVector;
							ipPlane.GetNormal(NormalVector);
							ipPlane.GetOrigin(Origin);
							ipPlane.GetDirections(FirstVector,SecondVector);
							CATMathPlane MathPlane(Origin,FirstVector,-NormalVector);
							CATIGenerSpec_var spGenerSpec = piNewView->GetGenerSpec();
							if(spGenerSpec!=NULL_var)
							{
								spGenerSpec->SetProjPlane(MathPlane);
								//spGenerSpec->Set3DPointExtractionMode(0);
								CATISpecObject_var(spGenerSpec)->Update();
							}
							SetViewProperty(piNewView);
							//Add the view to the sheet
							if (piDftNewSheet!=NULL)
								piDftNewSheet->AddView(piNewViewMU);
							//Update View
							piNewView->Update(NULL_var);
							//Set View Position
							cout<<"#2 The View Position: "<<iformatwideth/4<<"--------"<<iformatheight/4<<endl;
							piNewViewMU->SetAxisData(iformatwideth/4,iformatheight/4);
							piNewViewMU->LinkWith(piFrontViewMU,AUTOMATIC);
							break;
						}
					case 3:
						{
							piNewView->SetViewType(LeftView);
							piNewView->SetDoc(iLinkable);
							CATMathVector FirstVector;
							CATMathVector SecondVector;
							CATMathPoint Origin;
							CATMathVector NormalVector;
							ipPlane.GetOrigin(Origin);
							ipPlane.GetNormal(NormalVector);
							ipPlane.GetDirections(FirstVector,SecondVector);
							CATMathPlane MathPlane(Origin,NormalVector,SecondVector);
							CATIGenerSpec_var spGenerSpec = piNewView->GetGenerSpec();
							if(spGenerSpec!=NULL_var)
							{
								spGenerSpec->SetProjPlane(MathPlane);
								spGenerSpec->Set3DPointExtractionMode(0);
								CATISpecObject_var(spGenerSpec)->Update();
							}
							SetViewProperty(piNewView);
							//Add the view to the sheet
							if (piDftNewSheet!=NULL)
								piDftNewSheet->AddView(piNewViewMU);
							//Update View
							piNewView->Update(NULL_var);
							//Set View Position
							cout<<"#3 The View Position: "<<iformatwideth/2<<"--------"<<3*iformatheight/4<<endl;
							piNewViewMU->SetAxisData(iformatwideth/2,3*iformatheight/4);
							piNewViewMU->LinkWith(piFrontViewMU,AUTOMATIC);
							break;
						}
					case 4:
						{
							piNewView->SetViewType(IsomView);
							piNewView->SetDoc(iLinkable);
							CATMathPoint Origin;
							ipPlane.GetOrigin(Origin);
							CATMathPlane NewPlane = ipPlane;
							CATMathVector VectorNomal=NewPlane.GetNormal();
							CATMathTransformation iTrans1(-CATPI/4,CATMathLine(Origin,VectorNomal));
							CATMathPlane NewMathPlane=iTrans1*NewPlane;
							CATMathVector VectorOne;
							NewMathPlane.GetFirstDirection(VectorOne);
							CATMathTransformation iTrans2(CATAtan(CATSqrt(2.0)),CATMathLine(Origin,VectorOne));
							CATMathPlane EndNewMathPlane=iTrans2*NewMathPlane;
							CATIGenerSpec_var spGenerSpec = piNewView->GetGenerSpec();
							if(spGenerSpec!=NULL_var)
							{
								spGenerSpec->SetProjPlane(EndNewMathPlane);
								spGenerSpec->Set3DPointExtractionMode(0);
								CATISpecObject_var(spGenerSpec)->Update();
							}
							SetViewProperty(piNewView);
							//Add the view to the sheet
							if (piDftNewSheet!=NULL)
								piDftNewSheet->AddView(piNewViewMU);
							//Update View
							piNewView->Update(NULL_var);
							//Set View Position
							cout<<"#4 The View Position: "<<iformatwideth/2<<"--------"<<iformatheight/4<<endl;
							piNewViewMU->SetAxisData(iformatwideth/2,iformatheight/4);
							piNewViewMU->LinkWith(piFrontViewMU,AUTOMATIC);
							break;
						}
					}

					// Activates this new view in the new sheet
					CATIDftView *piDftNewView=NULL;
					if (SUCCEEDED(piNewView->QueryInterface(IID_CATIDftView,(void **)&piDftNewView)))
					{
						piDftNewSheet->SetDefaultActiveView(piDftNewView);
						//piDftNewView->SetViewName (iName);
					}

					spNewView = piNewView;
					// Memory cleaning
					if(piNewView!=NULL)
					{
						piNewView->Release();
						piNewView = NULL;
					}
					if(piNewViewMU!=NULL)
					{
						piNewViewMU->Release();
						piNewViewMU = NULL;
					}
				}
			}
		}
	}

}

HRESULT SJDPulicMethodClass::SetViewProperty(CATIView_var spView)
{
	cout<<"Set HideLine Is Show"<<endl;
	HRESULT rc=S_OK;
	CATIDftView* piDftView=NULL;
	rc=spView->QueryInterface(IID_CATIDftView,(void**)&piDftView);
	if(FAILED(rc)||piDftView==NULL)
		return E_FAIL;

	IUnknown *piGenView = NULL;
	rc=piDftView->GetApplicativeExtension(IID_CATIDftGenView,&piGenView);
	piDftView->Release();
	piDftView=NULL;
	if(FAILED(rc)||piGenView==NULL)
		return E_FAIL;

	CATIDftGenView* piDftGenView=NULL;
	rc=piGenView->QueryInterface(IID_CATIDftGenView, (void**) & piDftGenView);
	piGenView->Release();
	piGenView=NULL;
	if(FAILED(rc)||piDftGenView==NULL)
		return E_FAIL;

	rc=piDftGenView->SetShowHidden(FALSE);
	piDftGenView->Release();
	piDftGenView=NULL;
	if(FAILED(rc))
		return E_FAIL;

	return S_OK;
}

\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\
CATPlane_var SJDPulicMethodClass::TransferPlane(const CATISpecObject_var& ispPlane)
{
	CATPlane_var spPlane = NULL_var;
	CATBody_var PlaneBody = NULL_var;

	PlaneBody = GetBodyFromFeature(ispPlane);

	CATLISTP(CATCell) LISTCell; 

	PlaneBody->GetAllCells( LISTCell, 2 ); 

	//cout<<LISTCell.Size()<<endl<<flush;
	for( int index = 1; index <= LISTCell.Size(); index++ ){ 
		CATCell *pPlaneCell = LISTCell[index]; 
		if(!pPlaneCell){ 
			continue; 
		} 
		CATCell_var spPlaneCell = pPlaneCell; 
		if(!spPlaneCell){ 
			continue; 
		}
		CATFace_var spPlaneFace = spPlaneCell;
		CATSurface_var spPlaneSurface = spPlaneFace->GetSurface();
		HRESULT rc = spPlaneSurface->QueryInterface(IID_CATPlane,(void**)&spPlane);
	}
	return spPlane;
}


\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\
//标注文字
CATBoolean YFJCLayOutCmd::CreateText(CATIDftView *piView,double *iPosition,CATUnicodeString TextString,CATISpecObject_var ispTarget)
{
	double iTailPoint[2];
	iTailPoint[0]= iPosition[0]+5;
	iTailPoint[1]= iPosition[1]+5;
	CATIDrwAnnotationFactory_var spAnnFactory=NULL_var;
	piView->QueryInterface(IID_CATIDrwAnnotationFactory,(void **)&spAnnFactory);
	CATIDftText *piDftText = NULL;
	if (SUCCEEDED(spAnnFactory->CreateDftText(iTailPoint, &piDftText)))
	{
		wchar_t *ptxtChar1 = new wchar_t[TextString.GetLengthInChar()+1];
		TextString.ConvertToWChar(ptxtChar1);
		piDftText->SetString(ptxtChar1);
		delete [] ptxtChar1;
		ptxtChar1 = NULL;

		CATIDftTextProperties *pTextProp = NULL;
		if (SUCCEEDED(piDftText->GetTextProperties(&pTextProp)))
		{
			const wchar_t* iFontName = L"FangSong_GB2312 (TrueType)";
			pTextProp->SetFontName(iFontName);
			pTextProp->SetFontSize(3.5);
			pTextProp-> Refresh();
			pTextProp->Release();
			pTextProp=NULL;
		}

		CATIDftElementWithLeader *pDftElementLeader= NULL;
		HRESULT rc = piDftText->QueryInterface(IID_CATIDftElementWithLeader,(void **)&pDftElementLeader);
		if(FAILED(rc) || pDftElementLeader==NULL)
		{ 
			cout<<"Failed to QueryInterface CATIDftElementWithLeader."<<endl;
			return FALSE;
		}

		SymbolType  type = (SymbolType)17;
		CATIDftLeader * pDftLeader = NULL;
		rc = pDftElementLeader->AddLeader(1,iPosition,&pDftLeader,type);
		if(FAILED(rc) || pDftLeader==NULL)
		{
			cout<<"Failed to AddLeader."<<endl;
			return FALSE;
		}
		IUnknown *iTarget = NULL;
		rc = ispTarget->QueryInterface(IID_IUnknown,(void **)&iTarget);
		pDftLeader->SetTarget(iTarget,iPosition);
		pDftElementLeader->Release();
		pDftElementLeader=NULL;
		iTarget->Release();
		iTarget=NULL;
	}

	return TRUE;
}

\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\
HRESULT YFJCLayOutCmd::CreateRadiusDimension( CATIUnknownList* piCircleList, CATIDrwAnnotationFactory_var spDrwAnnotationFactory, CATIDftView* piDftView)
{
	HRESULT hr=S_OK;
	IUnknown* ptitem0=NULL;
	unsigned int elenum;
	piCircleList->Count(&elenum);

	CATIDftGenGeom* piptGenGeom0=NULL;
	for (int i=0;i<elenum;i++)
	{
		piCircleList->Item(i, &ptitem0);
		if (NULL==ptitem0)
		{
			return CATStatusChangeRCAborted;
		}

		ptitem0->QueryInterface(IID_CATIDftGenGeom, (void**)&piptGenGeom0);
		if (NULL==piptGenGeom0)
		{
			cout<<"piptGenGeom0"<<endl;
			return CATStatusChangeRCAborted;
		}

		CATISpecObject_var spDrwObj0=NULL_var;
		piptGenGeom0->QueryInterface(IID_CATISpecObject, (void**)&spDrwObj0);

		IDMCurve2D_var spCurve=spDrwObj0;
		double  pStartPoint[2]={0};
		double  pEndPoint[2]={0};
		spCurve->GetEndPoints(pStartPoint, pEndPoint);  
		double dimensionpt[2]={0};
		if (pStartPoint[0]>pEndPoint[0])
		{
			dimensionpt[0]=pEndPoint[0]+(pStartPoint[0]-pEndPoint[0])/2;
			dimensionpt[1]=pEndPoint[1]-(pEndPoint[1]-pStartPoint[1])/2;
		}
		else
		{
			dimensionpt[0]=pStartPoint[0]+(pEndPoint[0]-pStartPoint[0])/2;
			dimensionpt[1]=pStartPoint[1]-(pStartPoint[1]-pEndPoint[1])/2;
		}

		CATIUnknownList* piRadiusList=NULL; 
		piDftView->GetComponents(IID_CATIDrwGenDrawShape,&piRadiusList);
		//判断线性
		piRadiusList->Add(0,ptitem0);	
		CATDimDefinition dimDef;
		dimDef.Orientation = DrwDimAuto;
		CATDrwDimType dimType=DrwDimRadius;
		double* pts[2];
		pts[0]=dimensionpt;
		pts[1]=dimensionpt+1;

		CATIDrwDimDimension* piNewDrwDimDimension=NULL;
		spDrwAnnotationFactory->CreateDimension( piRadiusList,pts,dimType,&dimDef,&piNewDrwDimDimension);

		CATIDrwDimValue_var spDrwDimValue=piNewDrwDimDimension->GetValue();
		CATIADrawingDimValue *DrwDimValue = NULL;
		CATIADrawingDimension *DrwDimension = NULL;
		HRESULT rc = piNewDrwDimDimension->QueryInterface(IID_CATIADrawingDimension,(void**)&DrwDimension);
		if (DrwDimension!=NULL)
		{
			DrwDimension->GetValue(DrwDimValue);
			DrwDimValue->SetFormatPrecision(1,0.1);
		}

		CATIModelEvents_var spEvent=piNewDrwDimDimension;

		CATIDrwTextProperties_var spDimensionTextProperties=NULL_var;
		piNewDrwDimDimension->QueryInterface(IID_CATIDrwTextProperties,(void**)&spDimensionTextProperties);
		if (NULL_var==spDimensionTextProperties)
		{
			cout<<"failed in getting CATIDrwTextProperties!"<<endl;
			return hr ;
		}
		spDimensionTextProperties->SetFontName("FangSong_GB2312 (TrueType)");
		spDimensionTextProperties->SetFontSize(5.0);

		spDimensionTextProperties->Refresh(CATDrwRefreshVisu);
		CATModify notify(piNewDrwDimDimension);
		spEvent->Dispatch( notify);
	}

	return hr;
}
```
```cpp
//跨文档多选相关
CATOtherDocumentAgent*_pSelectPartAgent;
_pSelectPartAgent=new CATOtherDocumentAgent("ObjectAgent","CAADegSampleMultiDocumentCommand","CAADegMultiDocCmd");//CATMultiDocumentCommand CATBasicMultiDocumentCommand
_pSelectPartAgent->AddElementType("CATIProduct");
_pSelectPartAgent->AddElementType("CATIPrtPart");
_pSelectPartAgent->SetBehavior(CATDlgEngMultiAcquisition|CATDlgEngWithPrevaluation|CATDlgEngWithCSO|CATDlgEngRepeat|CATDlgEngNotReactivated);//CATDlgEngOneShot CATDlgEngRepeat

//-------------------------------------------------------------------------
// SelectPart ()
//-------------------------------------------------------------------------
CATBoolean YFJCCreateJoinCmd::SelectSWPart( void *data )
{
	HRESULT rc=E_FAIL;

	if (_pHSO)
		_pHSO->Empty();

	CATFrmEditor * pEditor =GetEditor();
	CATCSO * pCSO = NULL ;
	if ( NULL != pEditor )
	{
		pCSO = pEditor->GetCSO() ;
	}

	CATSO * pSO = NULL ;

	pSO= _pSelectPartAgent->GetListOfValues( )  ;

	//_pYFJCCreateJoinDlg->GetSelectorList(1)->ClearLine();

	if ( NULL != pSO )
	{
		int lg = pSO->GetSize();

		for ( int i=0 ; i < lg ; i++)
		{
			// In case of Dialog Engine, the SO contains CATPathElement
			// The cast is possible
			//
			CATPathElement * pPath = (CATPathElement*) (*pSO)[i] ;

			if ( NULL != pPath )
			{
				// Gets the leaf of the path
				int leaf = ( pPath->GetSize() -1 );

				// Set the complete path of the current element
				if ( NULL != pCSO )
					pCSO->AddElement(pPath);

				// To decode the selected element
				CATBaseUnknown * pElt = (*pPath)[leaf];

				CATIAlias_var spAlias=pElt;
				_pYFJCCreateJoinDlg->GetSelectorList(1)->SetLine(spAlias->GetAlias(),(i-1),CATDlgDataAdd );

			}
		}
	}

	_pSelectPartAgent->InitializeAcquisition(); 
}
```

```cpp
//get set属性相关
HRESULT YFJEJoinGMAW::SetConnectorObject(CATLISTV(CATISpecObject_var) iLstSpecObjects) 
{
	// Get attribute 得到属性
	CATISpecAttrAccess_var spSpecAttrAccess(this);
	if (NULL_var == spSpecAttrAccess) return E_FAIL;

	CATISpecAttrKey* piSpecAttrKey = NULL;
	piSpecAttrKey = spSpecAttrAccess->GetAttrKey("ConnectorObject");
	if (NULL == piSpecAttrKey) return E_FAIL;

	spSpecAttrAccess->UnsetAttributeValue(piSpecAttrKey);

	for (int i=1;i<=iLstSpecObjects.Size();i++)
	{
		spSpecAttrAccess->SetSpecObject(piSpecAttrKey,iLstSpecObjects[i],0,FALSE);	
	}
	piSpecAttrKey->Release();
	piSpecAttrKey = NULL;

	return S_OK;

}

HRESULT YFJEJoinGMAW::GetConnectorObject(CATLISTV(CATISpecObject_var) &oLstSpecObjects) 
{
	// Get attribute 得到属性
	CATISpecAttrAccess_var spSpecAttrAccess(this);
	if (NULL_var == spSpecAttrAccess) return E_FAIL;

	CATISpecAttrKey* piSpecAttrKey = spSpecAttrAccess->GetAttrKey("ConnectorObject");
	if (NULL == piSpecAttrKey) return E_FAIL;

	int size=spSpecAttrAccess->GetListSize(piSpecAttrKey);

	for (int i=1;i<=size;i++)
	{
		CATISpecObject_var spiLinkObject=spSpecAttrAccess->GetSpecObject(piSpecAttrKey,i) ;
		if (spiLinkObject==NULL_var)
		{
			return E_FAIL;
		}

		oLstSpecObjects.Append(CATISpecObject_var(spiLinkObject));
	}

	piSpecAttrKey->Release();
	piSpecAttrKey = NULL;

	return S_OK;
}
```
```cpp
//包围盒相关
HRESULT GetViewBoundingBox(CATIDftView_var piSectionView,float &xmin,float &xmax,float &ymin,float &ymax)
{
	CATI2DGeoVisu   * pI2DGeoVisu = NULL;
	HRESULT rc = piSectionView->QueryInterface(IID_CATI2DGeoVisu, (void**) &pI2DGeoVisu);
	if (FAILED(rc) || pI2DGeoVisu == NULL)
	{
		return FALSE;
	}

	CAT2DRep * prepChild = NULL;
	prepChild=(CAT2DRep *) (pI2DGeoVisu->GetRep());	
	if (prepChild==NULL)
	{
		return FALSE;
	}

	CAT2DBoundingBox  p2DBoundingBox=prepChild->GetBoundingElement();
	p2DBoundingBox.GetParameter(&xmin,&xmax,&ymin,&ymax);
	//cout<<"xmin:"<<xmin<<"xmax:"<<xmax<<"ymin:"<<ymin<<"ymax:"<<ymax<<endl;

	return TRUE;
}
```
```cpp
//CATIA License相关
//CATISysDynLicenseSettingAtt为检查License的API

CATISysDynLicenseSettingAtt* pSysLicenseSettingAtt = NULL;

HRESULT rc = CATInstantiateC omponent("CATSysDynLicenseSettingCtrl",

IID_CATISysDynLicenseSettingAtt, (void **)&pSysLicenseSettingAtt);

if(pSysLicenseSettingAtt != NULL||FAILED(rc))

{

cout<<"Successful in pSysLicenseSettingAtt"<

}

else

{

cout<<"Error in pSysLicenseSettingAtt"<

}

CATUnicodeString iLicenseName = "FMS.prd";

CATUnicodeString oValue ;

rc = pSysLicenseSettingAtt->GetLicense(&iLicenseName, &oValue);

CATUnicodeString iLicenseName2 = "_SA2.slt+";

CATUnicodeString oValue2 ;

rc = pSysLicenseSettingAtt->GetLicense(&iLicenseName2, &oValue2);

if(oValue == "NotRequested" || oValue2 == "NotRequested")//如果license不存在，则跳出面板提示license不存在，让其选择License

{

//cout<<"License Not Selected!"<

::MessageBox(NULL,L"FMS And SA2 License didn't granted,please check

License!","License Error",MB_OK);

}

else cout<<"License Selected"<
```

```cpp
//距离 垂线 最小距离相关
//连接件  
HRESULTYFJCKBEJoinGeneraClass::GetNormaleOnSurf(CATGeoFactory*piGeomFactory,
												CATBody*pBodySurf,CATMathPoint&pRefSurfacePnt,CATMathPoint&oPt,CATMathVector&
												oNormalVector)
{
	HRESULTrc=CATReturnFailure;
	doubleMinDist=1.0e35;
	CATBooleaniSearchOnBoundary=TRUE;
	CATSkillValueiProjectMode=BASIC;
	CATOrientationOrientationBody;
	CATOrientationOrientationSur;
	if(!pBodySurf)returnCATReturnFailure;
	CATLISTP(CATCell)SurfList;
	pBodySurf->GetAllCells(SurfList,2);
	intDimension=2;
	CATOrientationOri;
	CATSoftwareConfiguration*pLocalConfig=newCATSoftwareConfiguration();
	CATDomain_varDomain=NULL_var;
	Domain=pBodySurf->GetDomain(1);
	if(!!Domain)
	{
		CATLISTP(CATCell)SurfList;
		pBodySurf->GetAllCells(SurfList,Dimension);
		//cout<<"(GetNormaleOnSurf)-SurfListe="<<SurfList.Size()<<endl;
		for(intii=1;ii<=SurfList.Size();ii++)
		{
			CATLONG32iRank=Domain->GetCellRank(SurfList[ii],&Ori);
#ifdefDEBUG_TOPOLOGY
			cout<<"(GetNormaleOnSurf)-Surf["<<ii<<"]"<<endl;
			cout<<"(GetNormaleOnSurf)-Rank"<<iRank<<"/Orientation="<<
				Ori<<endl;
#endif
			CATFace*pSurfFace=(CATFace*)(SurfList[ii]);
			if(pSurfFace)
			{
				CATSurface*pSurface=pSurfFace->GetSurface(&OrientationSur);
				if(pSurface)
				{
					OrientationBody=OrientationSur*Ori;
#ifdefDEBUG_TOPOLOGY
					cout<<"(GetNormaleOnSurf)-Ori"<<Ori
						<<endl;
					cout<<"(GetNormaleOnSurf)-Orientation"<<
						OrientationSur<<endl;
					cout<<"(GetNormaleOnSurf)-OrientBody"<<
						OrientationBody<<endl;
#endif
					CATSurParamSurfParm;
					CATDistanceMinPtSur*pProjectionOpe=
						CATCreateDistanceMin(piGeomFactory,pLocalConfig,
						(constCATMathPoint)pRefSurfacePnt,
						(constCATSurface*)pSurface,
						iSearchOnBoundary,
						iProjectMode);
					if(pProjectionOpe)
					{
						SurfParm=pProjectionOpe->GetSurParam();
						doubleSurfDist=pProjectionOpe->GetDistance();
						CATPointOnSurface*pOnSurfacePnt=
							pProjectionOpe->GetPointOnSurface();
						CATPoint*pOnSurfPnt=(CATPoint*)pOnSurfacePnt;
						if(pOnSurfPnt)
						{
							CATMathPointpMathPntOnSurface=
								pOnSurfPnt->GetMathPoint();
							CATMathDirectionSurfNorDir;
							pSurface->EvalNormal(SurfParm,SurfNorDir);
							CATMathVectorFaceNorVec=
								(OrientationBody==CATOrientationPositive)?SurfNorDir:-SurfNorDir;;
							//(CATMathVector)SurfNorDir*OrientationSur
							if(SurfDist<MinDist)
							{
#ifdefDEBUG_TOPOLOGY
								cout<<"(GetNormaleOnSurf)dist["<<ii<<"]=
									"<<SurfDist<<endl;
#endif
									MinDist=SurfDist;
								oPt=pMathPntOnSurface;
								oNormalVector=FaceNorVec;
								rc=CATReturnSuccess;
							}
						}//PointOk=PtProj
						//Modif1
						deletepProjectionOpe;pProjectionOpe=NULL;
						if(pLocalConfig)pLocalConfig->Release();
						pLocalConfig=NULL;
					}//ProjOpe
				}
			}//Surface
		}//LooponSurfaceListe
	}//Domain
	returnrc;
}
HRESULTYFJCKBEJoinGeneraClass::GetNormalOnFace(CATGeoFactory_varispiGeoFactory,
											   CATMathPoint
											   iMinDisMathPointOnSurafce,
											   CATSurface_var
											   spMinDisSurface,
											   CATMathVector
											   &minVector)
{
	CATSoftwareConfiguration*pConfig=newCATSoftwareConfiguration();
	//获取起点在面的方向
	CATDistanceMinPtSur*pDistMinPtSurOpe
		=CATCreateDistanceMin(ispiGeoFactory,pConfig,iMinDisMathPointOnSurafce,
		spMinDisSurface,TRUE);
	if(pDistMinPtSurOpe==NULL)
	{
		cout<<"CATCreateDistanceMinFailed:"<<endl;
		//iMinDisMathPointOnSurafce.Dump();
		//InsertInGeoSet(spMinDisFaceBody,pYFDatumFactory,NULL_var);
		returnE_FAIL;
	}
	CATSurParamParam;
	Param=pDistMinPtSurOpe->GetSurParam();
	CATMathDirectionioNormalVect;
	spMinDisSurface->EvalNormal(Param,ioNormalVect);
	minVector=ioNormalVect;
	if(pDistMinPtSurOpe!=NULL)
	{
		deletepDistMinPtSurOpe;
		pDistMinPtSurOpe=NULL;
	}
	returnS_OK;
}
```
```cpp
//Volume 点在实体内外相关 Location
CATVolume_var YFJCKBEJoinGeneraClass::GetBodyVolume(CATBody_var spBody)
{
	CATLISTP(CATCell) spLstVolume;
	spBody->GetAllCells(spLstVolume,3);
	int nSize = spLstVolume.Size();

	CATVolume_var spVolume = NULL_var;
	if (nSize)
	{
		spVolume = spLstVolume[1];
	}

	return spVolume;
}
int YFJCKBEJoinGeneraClass::TestPtInVol(CATGeoFactory* piGeoFactory, CATTopData* pTopdata, CATBody_var spiBody, CATMathPoint ptIn)
{
	int iRet = -1;
	CATVolume_var spBodyVolume = GetBodyVolume(spiBody);
	CATTry
	{
		CATPositionPtVolOperator* pPosPtVolOpe = CATCreatePositionPtVolOperator(piGeoFactory, pTopdata, ptIn, spBodyVolume);
		if (pPosPtVolOpe == NULL) return iRet;
		pPosPtVolOpe->Run();
		if ( CATLocationOuter == pPosPtVolOpe->GetLocationResult()) iRet = 0;//out
		if ( CATLocationInner == pPosPtVolOpe->GetLocationResult()) iRet = 1;//in
		if ( CATLocationFull == pPosPtVolOpe->GetLocationResult()) iRet = 2;//on
		delete pPosPtVolOpe;  
		pPosPtVolOpe = NULL;
	}
	CATCatch(CATError,perror)
	{
		iRet=-1;
	}
	CATEndTry;
	return iRet;
}
```

```cpp
//各种元素id tag相关
	 CATIBRepAccess_var spObjectAccess = pSelection;
	 CATIMfGeometryAccess_var spGeoAccess = pSelection;
	 if (spGeoAccess!=NULL_var)
	 {	
	 	if (spGeoAccess!=NULL_var)
	 	{	
	 		CATLISTV(CATBaseUnknown_var) Brep;
	 		spGeoAccess->GetBReps("MfKeyExtrudedFrom",spSketch,Brep);
	 		cout<<"KK"<<endl;
	 	}

	 	//CATLISTP(CATIBRepAccess) ListUnGroup;
	 	//ListUnGroup = spObjectAccess->UnGroup(NULL_var,MfGeneration);
	 	//for (int i=1;i<=ListUnGroup.Size();i++)
	 	//{
	 	//	
	 	//}
	 }

	 if (spAccess!=NULL_var)
	 {	
		 CATISpecObject_var spObject = spAccess->GetSelectingFeature();
		 CATISpecObject_var spLastObject = spAccess ->GetLastFeature();
		 CATISpecObject_var spYountst = spAccess->GetInitialMasterFeature();

	 	 //CATPathElement *Path1 = SJDBSPublicLooserClass::GetFullPath(_pEditor,spYountst);
	 	 //SJDBSPublicLooserClass::OutputPath(Path1);
	 	 //_pHSO->AddElement(Path1);
	 	
	 	 CATLISTV(CATBaseUnknown_var) spCells = spAccess->GetBReps()

	 	CATLISTV(CATISpecObject_var) ListNecessary;
	 	ListNecessary = spAccess->GetNecessaryFeatures(MfRelimited);

	 	//cout<<"Necessary Features:"<<endl;
	 	//for (int i=1;i<=ListNecessary.Size();i++)
	 	//{
	 	//	CATPathElement *Path = SJDBSPublicLooserClass::GetFullPath(_pEditor,ListNecessary[i]);
	 	//	SJDBSPublicLooserClass::OutputPath(Path);
	 	//	_pHSO->AddElement(Path);
	 	//}

	 	//CATISpecObject_var spSketch = ListNecessary[2];

	 	CATLISTP(CATIBRepAccess) ListAncestors;
	 	ListAncestors = spAccess->GetAncestors();
	 	cout<<"Ancestor :"<<endl;
	 	for (int i=1;i<=ListAncestors.Size();i++)
	 	{
	 		//CATPathElement *Path = SJDBSPublicLooserClass::GetFullPath(_pEditor,ListAncestors[i]);
	 		//SJDBSPublicLooserClass::OutputPath(Path);
	 		//_pHSO->AddElement(Path);
	 		CATIBRepAccess_var spBRep = ListAncestors[i];
	 		CATLISTP(CATIBRepAccess) ListAncestors1;
	 		ListAncestors1= spBRep->GetAncestors();
	 		int w = spBRep->IsSameLabel(spAccess);

	 		for (int k=1;k<=ListAncestors1.Size();k++)
	 		{
	 			CATPathElement *Path = SJDBSPublicLooserClass::GetFullPath(_pEditor,ListAncestors1[k]);
	 			SJDBSPublicLooserClass::OutputPath(Path);
	 			_pHSO->AddElement(Path);


	 		}
	 	}

	 	CATLISTV(CATBaseUnknown_var) ListGeom;
	 	int k = spAccess->GetGeometries(ListGeom);

	 	 CATLISTV(CATBaseUnknown_var) ListResolveFaces;
	 	 CATListOfInt IntList;
	 	 ListResolveFaces = spAccess->ResolveFaces(IntList);

	 	  CATLISTP(CATIBRepAccess) ListUnGroup;
	 	ListUnGroup =   spAccess->UnGroup(NULL_var,MfGeneration);
	 	
	 	cout<<"Child :"<<endl;
	 	for (int i = 1;i<=ListUnGroup.Size();i++)
	 	{
	 		CATPathElement *Path = SJDBSPublicLooserClass::GetFullPath(_pEditor,ListUnGroup[i]);
	 		SJDBSPublicLooserClass::OutputPath(Path);
	 		_pHSO->AddElement(Path);
	 	}

	 	CATUnicodeString Name = spAccess->GetMechanicalExtendedLabel(spObject,MfRelimited);//Name = {"Z10G44692B11.I.45.11.S.35.2(E,28(E,27(E,26(E,13,1)(E,11))#5))0.18.11.S.9.2(E,28,1)0.0."}
	 																																				  // Name = {"Z10G44692B11.W.9.2(E,13,1)0."}
	 	//CATUnicodeString LastName = 
	 	cout<<"KK"<<endl;
	 }

	 CATIPrtManageFeatBuild_var spManageBuild = pSelection;
	 if (spManageBuild!=NULL_var)
	 {	
	 CATISpecObject_var(spManageBuild)->SetUpToDate(FALSE);
	 spManageBuild->ReportIsNecessary();
	 spManageBuild->ReportNecessity();
	 CATISpecObject_var(spManageBuild)->Update();

	 CATListValCATBaseUnknown_var spInputList1;
	 CATListOfCATUnicodeString KeyList1;
	 spManageBuild->GetOperand(spInputList1,KeyList1);

	 CATCGMJournalList* pJournalList1 = spManageBuild->GetCurrentJournal();CATICGMObject CATGeometry 
	 if (pJournalList1!=NULL)
	 {	
	 	pJournalList1->Tass();
	 	SJDBSPublicLooserClass::TopDumpJournal(pJournalList1);
	 }

	 CATIStructureAnalyse_var  spStructure = spManageBuild;
	 if (spStructure!=NULL_var)
	 {	
	 	CATISpecObject_var(spManageBuild)->SetUpToDate(FALSE);
	 	CATListValCATBaseUnknown_var spInputList;
	 	spStructure->AnalyseDirectParents("CATBaseUnknown",spInputList);CATCell CATTopology
	 	CATListOfCATUnicodeString KeyList;

	 	for (int i=1;i<=spInputList.Size();i++)
	 	{
	 		KeyList.Append("UnknownKey");
	 	}
	 	spManageBuild->SetOperand(spInputList,KeyList);
	 	CATISpecObject_var(spManageBuild)->Update();
	 	
	 	CATCGMJournalList* pJournalList1 = spManageBuild->GetCurrentJournal();
	 	if (pJournalList1!=NULL)
	 	{	
	 		pJournalList1->Tass();
	 		SJDBSPublicLooserClass::TopDumpJournal(pJournalList1);
	 	}
	 CATIMfProcReport_var spProReport = pSelection;
	 if (spProReport!=NULL_var)
	 {
	 	/*spProReport->*/
	 	CATSoftwareConfiguration *pConfig = new CATSoftwareConfiguration();
	 	//spProReport->CreateProcReport(spInputList,KeyList);

	 	CATIGeometricalElement_var  hGeometricalElement(pSelection);
	 	if(NULL_var!=hGeometricalElement){

	 		hGeometricalElement->DeleteScope();
	 		// Creation du report
	 		CATIMfProcReport_var hMfProcReport(pSelection);
	 		if(NULL_var!=hMfProcReport) { 

	 			if(NULL!=pConfig){ 
	 				hMfProcReport->CreateProcReport(pConfig, spInputList, KeyList);
	 			}
	 			else  {
	 				hMfProcReport->CreateProcReport(spInputList, KeyList);
	 			}
	 		}
	      	CATCGMJournalList	*pJournalList= hMfProcReport->GetCGMJournalList(); 
	 		if (pJournalList!=NULL)
	 		{
	 			pJournalList ->Tass();
	 			SJDBSPublicLooserClass::TopDumpJournal(pJournalList);
	 		}
	 		
	 	}
	 }
	 spManageBuild->SetOperand(spInputList,KeyList);
	 
	  CATCGMJournalList* pJournalList = spProReport->GetCGMJournalList();
	  if (pJournalList!=NULL)
	  {	
	 	 pJournalList->Tass();
	 	 SJDBSPublicLooserClass::TopDumpJournal(pJournalList);
	  }
	 }
	 	}

	 if (_spFirstElement==NULL_var)
	 {
	 	_spFirstElement = pSelection;
	 	return TRUE;
	 }
	 


	 CATBody_var spBody = SJDBSPublicLooserClass::GetBodyFromFeature(CATISpecObject_var(pSelection));
	 CATGeoFactory* pContainer = spBody->GetFactory();
	 if (spBody!=NULL_var&&pContainer!=NULL)
	 {
	 	CATBody *pBody = pContainer->CreateBody();
	 	CATSoftwareConfiguration *pConfig = new CATSoftwareConfiguration();
	 	CATCGMJournalList *pJournalList = new CATCGMJournalList();
	 	CATTopData pTopData(pConfig,pJournalList);
	 	if (pBody)
	 	{
	 		CATICGMSmartBodyDuplicator* pSmartBody = pBody->CreateISmartDuplicator(spBody,pJournalList);
	 		pSmartBody->Run();
	 		CATCGMJournalList *List = pSmartBody->GetJournal();
	 		if (List)
	 		{
	 			SJDBSPublicLooserClass::TopDumpJournal(List);
	 			SJDBSPublicLooserClass::TopDumpJournal(pJournalList);
	 		}
	 		//pSmartBody->Get
	 	}
	 }

	 CATIPrtManageFeatBuild_var spBuildManage = pSelection;
	 if (spBuildManage!=NULL)
	 {	
	 	CATBoolean t1 = spBuildManage->ReportNecessity();
	 	spBuildManage->ReportIsNecessary()
	 	CATCGMJournalList *pJournalList = spBuildManage->GetCurrentJournal();
	 	SJDBSPublicLooserClass::TopDumpJournal(pJournalList);

	 	pJournalList =  spBuildManage->GetBooleanJournal();
	 	SJDBSPublicLooserClass::TopDumpJournal(pJournalList);


	 }
	 CATIMfProcReport_var spProcReport = pSelection;
	 if (spProcReport!=NULL_var)
	 {	
	 	CATSoftwareConfiguration *pConfig = new CATSoftwareConfiguration();
	 	HRESULT ds = spProcReport->CreateReportForDatum(pConfig);
	 	CATCGMJournalList *pJournalList = spProcReport->GetCGMJournalList();

	 	SJDBSPublicLooserClass::TopDumpJournal(pJournalList);
	 }
	 if (spBRepAccess!=NULL_var)
	 {
	 	 CATLISTP(CATIBRepAccess) ListBRep = spBRepAccess->GetAncestors(_spFirstElement);
	 	 for (int i=1;i<=ListBRep.Size();i++)
	 	 {
	 		 CATIBRepAccess_var spBRep = ListBRep[i];
	 		 CATLISTP(CATIBRepAccess) ListBRep1 = spBRep->GetAncestors();
	 		 for (int j=1;j<=ListBRep1.Size();j++)
	 		 {
	 			 CATIBRepAccess_var spBRep1 = ListBRep1[i];
	 			 CATPathElement path(spBRep1);
	 			 SJDBSPublicLooserClass::OutputPath(&path);
	 		 }
	 	 }
	 }

	 CATIMfProcReport_var spProcReport = pSelection;
	 CATCGMJournalList* pJournalList = spProcReport->GetCGMJournalList();
	 if (pJournalList!=NULL)
	 {
	 	cout<<"11"<<endl;
	 }

	 CATLISTP(CATCGMAttribute)  oListOfAttr;
	 spBody->GetListAttribute(oListOfAttr);
	 for (int i=1;i<=oListOfAttr.Size();i++)
	 {
		 CATCGMAttribute *Attribut = oListOfAttr[i];
		 cout<<"KK"<<endl;
	 }

	 CATILinkableObject_var spLink = pSelection;
	 if (spLink==NULL_var)
	 {
		 return FALSE;
	 }

	 //CATINamingContext *piNameContext = spLink->Get

	 CATListOfCATUnicodeString TempListString;
	 boolean b1=false;
	 spLink->ListSupportedAreasIdentifier(&TempListString,b1);
	 for (int i=1;i<=TempListString.Size();i++)
	 {
		 cout<<"Temp String ="<<TempListString[i]<<endl;
	 }

	 //	
	 //	CATIMfProcReport_var spReport = spLink;
	 //	if (spReport!=NULL_var)
	 //	{
	 //		 CATCGMJournalList *Journallist = spReport->GetCGMJournalList();
	 //// 		 if (Journallist!=NULL)
	 //// 		 {
	 //// 			cout<<"11"<<endl;
	 //// 		 }
	 //
	 //	}

	 SEQUENCE(octet) LastModification = spLink ->GetLastModificationId();
	 SEQUENCE(octet) LocatorType = spLink ->GetLocatorType();
	 SEQUENCE(octet) AdditionalInfos = spLink ->GetAdditionalInfos();
	 cout<<"Ne Assiss name = "<<CATIAlias_var(piSpecOnSurface)->GetAlias()<<endl;

	 CATUnicodeString Name = spLink->GetName(CATRelativeName);
	 cout<<"RelativeName:"<<Name<<endl;

	 //Name = {"11.S.17.2(E,53,0(E,41,2))0."}
	 //Name = {"11.S.35.2(E,28(E,27(E,26(E,13,2)(E,11))#5))0."}
	 //Name = {"11.W.9.2(E,13,2)0."}
	 //Name = {"11.I.45.11.S.35.2(E,28(E,27(E,26(E,13,2)(E,11))#5))0.18.11.S.9.2(E,28,2)0.0."}
	 //Name = {"11.I.34.11.S.24.2(E,29,0(E,1A)(E,23,18))0.34.11.S.24.2(E,29,0(E,1A)(E,23,22))0.0."}
	 //Name = {"11.I.32.11.S.22.2(E,9D(E,9C(E,89,10)))0.47.11.S.37.2(E,136(E,9D(E,9C(E,89,10)))(E,9D,1))0.0."}
	 //Name = {"11.B.8.2(E,147)0.0.0.1."}
	 CATUnicodeString Name1 = CATBaseUnknown_var(spLink)->ClassName();
	 cout<<"ClassName:"<<Name1<<endl;

	 SEQUENCE(octet) iD;
	 spLink->GetIdentifier(iD,b1);

	 int count = iD.length();
	 for (int i=0;i<count;i++)
	 {
		 octet Temp  = iD[i];
		 cout<<"id = "<<Temp<<endl;
	 }

	 CATIMfGeometryAccess_var spGeometryAccess = piReference;
	 if (spGeometryAccess!=NULL_var)
	 {	
		 CATLISTV(CATBaseUnknown_var) Cells;
		 spGeometryAccess->GetCells("Start",Cells);
		 for (int i = 1;i<=Cells.Size();i++)
		 {
			 CATILinkableObject_var spLink11 = Cells[i];
			 CATUnicodeString Name3 = spLink11->GetName(CATRelativeName);
			 cout<<"RelativeName:"<<Name3<<endl;
		 }
	 }

	 CATIBRepAccess_var spBRepAccess = spLink;
	 if (spBRepAccess!=NULL_var)
	 {	
		 CATLISTV(CATBaseUnknown_var) spAssiss ;
		 spBRepAccess->GetGeometries(spAssiss);

		 CATLISTV(CATISpecObject_var) spRAssiss;
		 spRAssiss = spBRepAccess->GetNecessaryFeatures();

		 for (int i=1;i<=spAssiss.Size();i++)
		 {
			 CATBaseUnknown_var spObject = spAssiss[i];
		 }

		 for (int i=1;i<=spRAssiss.Size();i++)
		 {
			 CATBaseUnknown_var spObject = spRAssiss[i];
		 }

		 CATUnicodeString Name ;
		 spBRepAccess->GetSymbolicLinkResolveView(Name);
		 cout<<"GetSymbolicLinkResolveView name:"<<Name<<endl;
	 }

	 }

```

```cpp
//上色 获取颜色相关
HRESULT SJDSWCheckMethod::SJDSetColorOnObject(CATISpecObject_var ispiSpecOnObject,unsigned int iRed,unsigned int iGreen,unsigned int iBlue,CATVisGeomType iGeoType)
{
	HRESULT rc=E_FAIL;

	if( !ispiSpecOnObject ) return rc;

	CATVisPropertiesValues AttributeValue;
	AttributeValue.SetColor(iRed,iGreen,iBlue);

	CATIVisProperties *piGraphProp=NULL;
	rc = ispiSpecOnObject->QueryInterface(IID_CATIVisProperties,(void **)&piGraphProp);
	if( FAILED(rc) || !piGraphProp ) return rc;

	rc = piGraphProp->SetPropertiesAtt(AttributeValue,CATVPColor,iGeoType);
	piGraphProp->Release();  piGraphProp = NULL;

	//Refresh view 3D
	rc = SJDRefreshView3D(ispiSpecOnObject);

	return rc;
}
HRESULT SJDSWCheckMethod::SJDGetColorOnObject(CATISpecObject_var ispiSpecOnObject,unsigned int &oRed,unsigned int &oGreen,unsigned int &oBlue)
{
	HRESULT rc=E_FAIL;

	if( !ispiSpecOnObject ) return rc;

	CATVisPropertiesValues AttributeValue;
	CATIVisProperties *piGraphProp=NULL;
	rc = ispiSpecOnObject->QueryInterface(IID_CATIVisProperties,(void **)&piGraphProp);
	if( FAILED(rc) || !piGraphProp ) return rc;

	rc = piGraphProp->GetPropertiesAtt(AttributeValue,CATVPColor);
	piGraphProp->Release();  piGraphProp = NULL;

	rc = AttributeValue.GetColor(oRed,oGreen,oBlue);

	return rc;
}
HRESULT SJDSWCheckMethod::SJDSetColorOnBRepObject(CATIBRepAccess_var ispiSubElement,unsigned int iRed,unsigned int iGreen,unsigned int iBlue,CATVisGeomType iGeoType)
{
	HRESULT rc=E_FAIL;

	if( !ispiSubElement ) return rc;

	CATVisPropertiesValues AttributeValue;
	AttributeValue.SetColor(iRed,iGreen,iBlue);

	CATIPersistentSubElement *piPersistentSubElement=NULL;
	rc = ispiSubElement->QueryInterface(IID_CATIPersistentSubElement,(void **)&piPersistentSubElement);
	if( FAILED(rc) || !piPersistentSubElement ) return rc;

	CATIVisProperties *piGraphProp=NULL;
	rc = piPersistentSubElement->GetVisPropertiesAccess(piGraphProp);
	piPersistentSubElement->Release(); piPersistentSubElement = NULL;
	if( FAILED(rc) || !piGraphProp ) return rc;

	rc = piGraphProp->SetPropertiesAtt(AttributeValue,CATVPColor,iGeoType);
	piGraphProp->Release();  piGraphProp = NULL;

	//Refresh view 3D
	CATISpecObject_var spiSpecOnLastFeature=NULL_var;
	spiSpecOnLastFeature = ispiSubElement->GetLastFeature();
	if( !!spiSpecOnLastFeature )
		rc = SJDRefreshView3D(spiSpecOnLastFeature);

	return rc;
}

HRESULT SJDSWCheckMethod::SJDGetColorOnBRepObject(CATIBRepAccess_var ispiSubElement,unsigned int &oRed,unsigned int &oGreen,unsigned int &oBlue)
{
	HRESULT rc=E_FAIL;

	if( !ispiSubElement ) return rc;

	CATIPersistentSubElement *piPersistentSubElement=NULL;
	rc = ispiSubElement->QueryInterface(IID_CATIPersistentSubElement,(void **)&piPersistentSubElement);
	if( FAILED(rc) || !piPersistentSubElement ) return rc;

	CATIVisProperties *piGraphProp=NULL;
	rc = piPersistentSubElement->GetVisPropertiesAccess(piGraphProp);
	piPersistentSubElement->Release(); piPersistentSubElement = NULL;
	if( FAILED(rc) || !piGraphProp ) return rc;

	CATVisPropertiesValues AttributeValue;
	rc = piGraphProp->GetPropertiesAtt(AttributeValue,CATVPColor);
	piGraphProp->Release(); piGraphProp = NULL;

	rc = AttributeValue.GetColor(oRed,oGreen,oBlue);

	return rc;
}

HRESULT SJDSWCheckMethod::SJDSetColorOnLstBRepObject(CATLISTP(CATIBRepAccess) iListFace,CATListOfInt iListRed,CATListOfInt iListGreen,CATListOfInt iListBlue)
{
	HRESULT rc=E_FAIL;

	int num;
	num = iListFace.Size();
	if( num < 1 ) return rc;

	CATListOfInt oListFailedFace;
	rc = CATMmrApplicativeAttributes::SetColorsOnFaces(iListFace,iListRed,iListGreen,iListBlue,oListFailedFace);

	//Get the list of specification object which will be update.
	int i;
	int oIndex;
	CATISpecObject_var spiSpecObj=NULL_var;
	CATIBRepAccess_var spiBRepAccess=NULL_var;
	CATLISTV(CATISpecObject_var) listUpdateSpec;
	for(i=1;i<=num;i++) {
		spiBRepAccess = iListFace[i];
		if( !spiBRepAccess ) continue;

		spiSpecObj = spiBRepAccess->GetLastFeature();
		if( !spiSpecObj ) continue;

		if( SJDCheckObjectIsExist(spiSpecObj,listUpdateSpec,oIndex) ) continue;

		listUpdateSpec.Append(spiSpecObj);
	}

	//Reresh view 3D of specification objects
	num = listUpdateSpec.Size();
	for(i=1;i<=num;i++) 
	{
		spiSpecObj = listUpdateSpec[i];
		if( !spiSpecObj ) continue;

		rc = SJDRefreshView3D(spiSpecObj);
	}

	listUpdateSpec.RemoveAll();
	if( oListFailedFace.Size() > 1 )
		oListFailedFace.RemoveAll();

	return rc;
}
HRESULT SJDSWCheckMethod::SJDGetColorOnLstBRepObject(CATLISTP(CATIBRepAccess) iListFace,CATListOfInt &oListRed,CATListOfInt &oListGreen,CATListOfInt &oListBlue)
{
	HRESULT rc=E_FAIL;

	if( iListFace.Size() < 1 ) return rc;

	rc = CATMmrApplicativeAttributes::GetColorsOnFaces( iListFace, oListRed,oListGreen,oListBlue);

	return rc;
}

//刷新显示相关
HRESULT SJDSWCheckMethod::SJDRefreshView3D(CATISpecObject_var ispiSpecOnObject)
{
	HRESULT rc=E_FAIL;

	if( !ispiSpecOnObject ) return rc;

	CATModify pModifyOnFather1(ispiSpecOnObject);
	CATIModelEvents_var spiModelEvents1(ispiSpecOnObject);
	if( !!spiModelEvents1 ) 
	{
		spiModelEvents1->Dispatch(pModifyOnFather1);
		rc = S_OK;
	}

	CATISpecObject *piFather=NULL;
	piFather = ispiSpecOnObject->GetFather();

	CATModify pModifyOnFather2(piFather);
	CATIModelEvents_var spiModelEvents2(piFather);
	if( !!spiModelEvents2 ) 
	{
		spiModelEvents2->Dispatch(pModifyOnFather2);
		rc = S_OK;
	}

	if( !!piFather ) { piFather->Release();  piFather = NULL; }

	return rc;
}
```

```cpp
//active path相关
void YFDatumGeneralClass::SetActivePath(CATIProduct_var ispInstanceProduct,CATIProduct_var ispiRootProduct)
{
	if (ispInstanceProduct==NULL_var||ispiRootProduct==NULL_var)
		return;

	if (ispInstanceProduct->IsEqual(ispiRootProduct))
		return ;

	CATFrmEditor * pEditor=NULL;
	pEditor = CATFrmEditor::GetCurrentEditor();
	if (pEditor==NULL)
		return;

	CATPathElement *pPath=GetDirectPath(ispInstanceProduct ,ispiRootProduct);
	if (pPath==NULL)
	{
		cout<<"GetDirectPath Failed"<<endl;
		return;
	}

	pEditor->SetActivePath(pPath);

}
```

```cpp
//define work object相关 定义工作对象
void CreateCubeFilletCmd::DefineInWorkObject(CATIPrtPart_var ispiPart,
											 int iToolType)
{
	CATIPartRequest *piPartAsRequest = NULL;
	HRESULT rc = ispiPart->QueryInterface(IID_CATIPartRequest, (void**)&piPartAsRequest);
	if (FAILED(rc)||piPartAsRequest == NULL)
	{
		return;
	}
	CATISpecObject_var spMainBody = NULL_var;
	rc = piPartAsRequest->GetMainBody("", spMainBody);
	if (spMainBody == NULL_var)
	{
		return;
	}
	CATIBasicTool_var spCurrentTool = ispiPart->GetCurrentTool();
	CATIMechanicalTool_var spMechanicalSet = spCurrentTool;
	CATIMmiNonOrderedGeometricalSet_var spGeometricalSet = spCurrentTool;
	if (iToolType == 1)
	{
		if (spMechanicalSet == NULL_var)
		{
			ispiPart->SetCurrentFeature(spMainBody);
		}
	}
	return;
}
```
```cpp
//第一大 第二大 相关
/* 先给第一大和第二大以及第一小和第二小的变量赋初值 */
if(a[0]>a[1]){
	max1=min2=a[0];
	max2=min1=a[1];
}else{
	max1=min2=a[1];
	max2=min1=a[0];
}
for(i=2;i<N;i++){
	if(a[i]>max1){
		max2=max1;
		max1=a[i];
	}else if(a[i]>max2){
		if(a[i]!=max1)max2=a[i]; /*加上条件，避免在数组中有双最大数时，找不到次大数*/
	}
	if(a[i]<min1){
		min2=min1;
		min1=a[i];
	}else if(a[i]<min2){
		if(a[i]!=min1)min2=a[i];
	}
}
```
```cpp
//截面 剖面 剖切面 相关
HRESULT SJDCutProductsCmd::CutBody(CATIProduct_var iProduct,CATMathAxis iAxis,CATIBasicTool_var &ospBasicTool)
{	
	HRESULT rc=S_OK;

	if (iProduct==NULL_var)
	{
		return E_FAIL;
	}

	CATIABase_var spBaseProduct=iProduct;
	CATIAProduct_var spCurrentProduct=spBaseProduct;

	if (spCurrentProduct==NULL_var)
	{
		return E_FAIL;
	}

	CATBaseDispatch *pTemp=NULL;
	CATIASection *pSection=NULL;
	CATIASection_var spSection=NULL_var;
	CATIAGroup *pNewGroup=NULL;
	CATIAGroup_var spNewGroup=NULL_var;
	CATIAGroups_var spAGroups=NULL_var;
	CATIASections_var spCurrentSections=NULL_var;
	CATUnicodeString FuctionsName;
	CATBSTR CFuctionsName;

	//得到Section对象
	FuctionsName="Sections";
	FuctionsName.ConvertToBSTR(&CFuctionsName);
	spCurrentProduct->GetTechnologicalObject(CFuctionsName,pTemp);
	spCurrentSections=pTemp;
	if (spCurrentSections==NULL_var)
	{
		return E_FAIL;
	}
	pTemp->Release();pTemp=NULL;
	spCurrentSections->AddFromSel(pSection);
	if (pSection==NULL)
	{
		return E_FAIL;
	}
	spSection=pSection; pSection->Release(); pSection=NULL;

	//得到Grops对象
	FuctionsName="Groups";
	FuctionsName.ConvertToBSTR(&CFuctionsName);
	spCurrentProduct->GetTechnologicalObject(CFuctionsName,pTemp);
	spAGroups=pTemp;
	if (spAGroups==NULL_var)
	{
		return E_FAIL;
	}
	pTemp->Release();pTemp=NULL;
	spAGroups->AddFromSel(pNewGroup);
	if (pNewGroup==NULL)
	{
		return E_FAIL;
	}

	spNewGroup=pNewGroup;
	pNewGroup->Release();pNewGroup=NULL;

	//将Product加入Group
	if (SUCCEEDED(spCurrentProduct->QueryInterface(IID_CATBaseDispatch,(void**)&pTemp))&&pTemp!=NULL)
	{	
		spNewGroup->AddExplicit(pTemp);
	}
	else
	{	
		return E_FAIL;
	}

	//将Group加入Section
	spSection->put_Group(spNewGroup);

	//设置Section属性
	//设置坐标系
	CATMathVector FirstDir;
	CATMathVector SendcondDir;
	CATMathVector ThirdDir;
	CATMathPoint Origin;

	iAxis.GetOrigin(Origin);
	iAxis.GetFirstDirection(FirstDir);
	iAxis.GetSecondDirection(SendcondDir);
	iAxis.GetThirdDirection(ThirdDir);

	double dPosition[12]={};
	dPosition[0]=FirstDir.GetX();
	dPosition[1]=FirstDir.GetY();
	dPosition[2]=FirstDir.GetZ();
	dPosition[3]=SendcondDir.GetX();
	dPosition[4]=SendcondDir.GetY();
	dPosition[5]=SendcondDir.GetZ();
	dPosition[6]=ThirdDir.GetX();
	dPosition[7]=ThirdDir.GetY();
	dPosition[8]=ThirdDir.GetZ();
	dPosition[9]=Origin.GetX();
	dPosition[10]=Origin.GetY();
	dPosition[11]=Origin.GetZ();

	CATSafeArrayVariant *Position=BuildSafeArrayVariant(dPosition,12);

	spSection->SetPosition(*Position);

	//设置大小
	spSection->put_Height(9999.);
	spSection->put_Width(9999.);

	//更新
	CATISpecObject_var spObjectSection=spSection;
	spObjectSection->Update();

	CATLong IsEmpty;
	spSection->IsEmpty(IsEmpty);
	if (!IsEmpty)
	{	
		//删除该section
		LifeCycleObject_var spLisfeCycle=spObjectSection;
		if (spLisfeCycle!=NULL_var)
		{
			spLisfeCycle->remove();
		}
		return E_FAIL;
	}

	rc=E_FAIL;
	//输出
	CATIADocument *pADocument=NULL;
	CATIAPartDocument_var spPartDocument=NULL_var;
	CATIAPart* pAPart=NULL;
	CATIPrtPart_var spPrtPart=NULL_var;
	CATIBasicTool_var spTool=NULL_var;
	spSection->Export(pADocument);
	if (pADocument!=NULL)
	{	
		spPartDocument=pADocument;
		if (spPartDocument!=NULL_var)
		{
			spPartDocument->get_Part(pAPart);
			if (pAPart!=NULL)
			{
				spPrtPart=pAPart;
				if (spPrtPart!=NULL_var)
				{
					ospBasicTool=spPrtPart->GetCurrentTool();
					if (ospBasicTool!=NULL_var)
					{	
						CATIAlias_var spAlias=ospBasicTool;
						CATUnicodeString Name=CATIAlias_var(iProduct)->GetAlias();
						spAlias->SetAlias(Name);
						rc=S_OK;
					}
				}
				pAPart->Release();pAPart=NULL;
			}
		}
	}
	else
	{	
		//删除该section
		LifeCycleObject_var spLisfeCycle=spObjectSection;
		if (spLisfeCycle!=NULL_var)
		{
			spLisfeCycle->remove();
		}
		rc=E_FAIL;
	}

	//删除该section
	LifeCycleObject_var spLisfeCycle=spObjectSection;
	if (spLisfeCycle!=NULL_var)
	{
		spLisfeCycle->remove();
	}

	return rc;
}
```
```cpp
//active root product相关 当前激活 product
void CAARCCreatePoint::CreatePointCmd(void * data)
{
	CATFrmEditor *pEditor = CATFrmEditor::GetCurrentEditor();

	CATPathElement activePath = pEditor->GetUIActiveObject();
	CATIProduct *activeProduct = (CATIProduct *)
		activePath.SearchObject(CATIProduct::ClassName());
	if (NULL == activeProduct) return;
	//
	// Query its PersistencyMode
	//
	CATIProduct_var spRefProd = activeProduct->GetReferenceProduct();
	activeProduct->Release();
	activeProduct = NULL;
	if (NULL_var == spRefProd) return;
	CATILinkableObject_var spLink(spRefProd);
	if (NULL_var == spLink) return;
	CATDocument *pDoc = spLink->GetDocument();

	//CATDocument *pDoc = pEditor->GetDocument();
	//if (NULL == pDoc)
	//{
	//	return 1;
	//}
	CATIContainerOfDocument_var spConOfDoc = pDoc;
	CATIContainer *piContainer = NULL;
	HRESULT hr = spConOfDoc->GetSpecContainer(piContainer);
	//if (FAILED(hr))
	//{
	//	return 2;
	//}
	CATIGSMFactory_var spGSMFactory = piContainer;

	double Coords[3] = {0,0,0};
	CATIGSMPoint_var spGSMPoint = spGSMFactory->CreatePoint(Coords);

	CATISpecObject_var spSpecObj = spGSMPoint;
	spSpecObj->Update();
	CATIGSMProceduralView_var spGSMProView = spSpecObj;
	spGSMProView->InsertInProceduralView();

}
```

```cpp
//clipping view 相关  2种方法 clippingview clip view clipview

//方法一
CATIDftView *piDftView=NULL;
rc=piView->QueryInterface(IID_CATIDftView,(void**)&piDftView);
if(FAILED(rc)||piDftView==NULL) return E_FAIL;

IUnknown* piGenView = NULL;
if(SUCCEEDED(piDftView->GetApplicativeExtension(IID_CATIDftGenView,&piGenView)))
{
	CATIDftGenView* piDftGenView = NULL;
	if(SUCCEEDED(piGenView->QueryInterface(IID_CATIDftGenView,(void**)&piDftGenView)))
	{
		//设置3DCliping的样式ClippingByBox
		piDftGenView->SetBox3DOptions();

		//设置Box的四个点，A为投影平面的原点，A->B为投影面的H方向，A->C为投影面的V方向，D->A为投影的方向
		CATMathPoint iPointA=CATMathPoint(iExtraMaxPt.GetX(),iExtraMinPt.GetY(),iExtraMinPt.GetZ());
		CATMathPoint iPointB=CATMathPoint(iExtraMinPt.GetX(),iExtraMinPt.GetY(),iExtraMinPt.GetZ());
		CATMathPoint iPointC=CATMathPoint(iExtraMaxPt.GetX(),iExtraMaxPt.GetY(),iExtraMinPt.GetZ());
		CATMathPoint iPointD=CATMathPoint(iExtraMaxPt.GetX(),iExtraMinPt.GetY(),iExtraMaxPt.GetZ());
		piDftGenView->SetBox3D(&iPointA,&iPointB,&iPointC,&iPointD);

		cout<<"iPointA:"<<endl;
		iPointA.Dump();

		cout<<"iPointB:"<<endl;
		iPointB.Dump();

		cout<<"iPointC:"<<endl;
		iPointC.Dump();

		cout<<"iPointD:"<<endl;
		iPointD.Dump();

		cout<<iPointA.DistanceTo(iPointB)<<endl;
		cout<<iPointA.DistanceTo(iPointC)<<endl;
		cout<<iPointA.DistanceTo(iPointD)<<endl;

	}
}

//方法二
HRESULT PipeSupportInstallDrawingCmd::AddClippingOnStrBGView(CATIView_var ispiView,
															 CATMathPlane iMathCutPlane,
															 CATMathPoint iMinPoint,
															 CATMathPoint iMaxPoint,               
															 CATBoolean bCliping)

{
	HRESULT rc=S_OK;

	if (!!bCliping)
	{
		CATIADrawingView *piADrwView = NULL;
		rc = ispiView->QueryInterface(IID_CATIADrawingView,(void **)&piADrwView); 
		if (FAILED(rc) || (NULL == piADrwView))
		{
			cout<<"QI CATIADrawingView Failed!"<<endl;
			return E_FAIL;
		}

		CATIAGenerativeViewBehavior *pAGenViewBehaviorOnFront = NULL;
		rc = piADrwView->get_GenerativeBehavior(pAGenViewBehaviorOnFront);
		if (FAILED(rc) || (NULL == pAGenViewBehaviorOnFront))
		{
			cout<<"Get CATIAGenerativeViewBehavior Failed!"<<endl;
			return E_FAIL;
		}

		double iBoxLL[2];
		double iBoxRH[2];
		Coord3DTransformTo2DOnPlane(iMathCutPlane,iMinPoint,iBoxLL);
		Coord3DTransformTo2DOnPlane(iMathCutPlane,iMaxPoint,iBoxRH);
		double dbl4Array[8]={iBoxLL[0],iBoxLL[1],iBoxLL[0],iBoxRH[1],iBoxRH[0],iBoxRH[1],iBoxRH[0],iBoxLL[1]};
		CATSafeArrayVariant* piSafeArrayOnProfile = BuildSafeArrayVariant(dbl4Array, 8);
		pAGenViewBehaviorOnFront->DefinePolygonalClippingView(*piSafeArrayOnProfile);
		pAGenViewBehaviorOnFront->ForceUpdate();
	}

	ispiView ->Update(NULL_var);

	return rc;
}
```