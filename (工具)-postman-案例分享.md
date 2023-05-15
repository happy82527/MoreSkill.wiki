# 資源下載

開發時整理的API 請求及設定 

<details>
<summary>hlcrmtest.postman_collection.json</summary>

```
{
	"info": {
		"_postman_id": "cbb77a3f-2291-41b5-bb37-e2358a5778e4",
		"name": "hlcrmtest",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json",
		"_exporter_id": "16473426"
	},
	"item": [
		{
			"name": "#ADMIN - 使用者資料",
			"item": [
				{
					"name": "報表產製",
					"item": [
						{
							"name": "PDF 使用者資訊",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"realname\" : \"林\"\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{URL}}/adminUser/exportPdf",
									"host": [
										"{{URL}}"
									],
									"path": [
										"adminUser",
										"exportPdf"
									]
								}
							},
							"response": []
						}
					]
				},
				{
					"name": "語言包",
					"item": [
						{
							"name": "導出語言包",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "formdata",
									"formdata": [
										{
											"key": "languagePackId",
											"value": "1",
											"type": "text"
										}
									]
								},
								"url": {
									"raw": "{{URL}}/adminLanguagePack/exportLanguagePackById",
									"host": [
										"{{URL}}"
									],
									"path": [
										"adminLanguagePack",
										"exportLanguagePackById"
									]
								}
							},
							"response": []
						}
					]
				},
				{
					"name": "檔案上傳",
					"item": [
						{
							"name": "獲取檔案",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "formdata",
									"formdata": [
										{
											"key": "batchId",
											"value": "738c904f2c194105b47a3ab862478907",
											"type": "text"
										}
									]
								},
								"url": {
									"raw": "{{URL}}/adminFile/copyJxcImg",
									"host": [
										"{{URL}}"
									],
									"path": [
										"adminFile",
										"copyJxcImg"
									]
								}
							},
							"response": []
						},
						{
							"name": "excel導入員工",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "formdata",
									"formdata": [
										{
											"key": "file",
											"type": "file",
											"src": "/C:/Users/11003221/Downloads/user_import.xlsx"
										}
									]
								},
								"url": {
									"raw": "{{URL}}/adminUser/excelImport",
									"host": [
										"{{URL}}"
									],
									"path": [
										"adminUser",
										"excelImport"
									]
								}
							},
							"response": []
						},
						{
							"name": "導入員工excel下載",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "formdata",
									"formdata": [
										{
											"key": "file",
											"type": "file",
											"src": "/C:/Users/11003221/Downloads/user_import.xlsx"
										}
									]
								},
								"url": {
									"raw": "{{URL}}/adminUser/downloadExcel",
									"host": [
										"{{URL}}"
									],
									"path": [
										"adminUser",
										"downloadExcel"
									]
								}
							},
							"response": []
						}
					]
				},
				{
					"name": "基本資料",
					"item": [
						{
							"name": "欄位資訊",
							"item": [
								{
									"name": "進銷存場景",
									"request": {
										"method": "POST",
										"header": [],
										"url": {
											"raw": "{{URL}}/jxcScene/queryScene/:label",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcScene",
												"queryScene",
												":label"
											],
											"variable": [
												{
													"key": "label",
													"value": "17"
												}
											]
										}
									},
									"response": []
								},
								{
									"name": "進銷存分頁",
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "raw",
											"raw": "{\r\n    \"page\": 1,\r\n    \"limit\": 15,\r\n    \"label\": 5\r\n}",
											"options": {
												"raw": {
													"language": "json"
												}
											}
										},
										"url": {
											"raw": "{{URL}}/jxcField/queryPageList/:lable",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcField",
												"queryPageList",
												":lable"
											],
											"variable": [
												{
													"key": "lable",
													"value": "17"
												}
											]
										}
									},
									"response": []
								},
								{
									"name": "查詢進銷存列表表頭",
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "raw",
											"raw": "{\r\n    \"label\": 5,\r\n    \"limit\": 15,\r\n    \"page\": 1\r\n}",
											"options": {
												"raw": {
													"language": "json"
												}
											}
										},
										"url": {
											"raw": "{{URL}}/jxcField/queryListHead/:lable",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcField",
												"queryListHead",
												":lable"
											],
											"variable": [
												{
													"key": "lable",
													"value": "17"
												}
											]
										}
									},
									"response": []
								},
								{
									"name": "查詢進銷存列表表頭隱藏和顯示",
									"request": {
										"method": "POST",
										"header": [],
										"url": {
											"raw": "{{URL}}/jxcFieldSort/queryFieldConfig/:lable",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcFieldSort",
												"queryFieldConfig",
												":lable"
											],
											"variable": [
												{
													"key": "lable",
													"value": "17"
												}
											]
										}
									},
									"response": []
								},
								{
									"name": "查詢進銷存欄位",
									"request": {
										"method": "POST",
										"header": [],
										"url": {
											"raw": "{{URL}}/jxcField/queryField/:label",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcField",
												"queryField",
												":label"
											],
											"variable": [
												{
													"key": "label",
													"value": "17"
												}
											]
										}
									},
									"response": []
								}
							]
						},
						{
							"name": "通過name查詢用戶",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"label\": 0,\r\n    \"limit\": 15,\r\n    \"page\": 1,\r\n    \"realname\": \"18811103088\"\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{URL}}/adminUser/queryUserList",
									"host": [
										"{{URL}}"
									],
									"path": [
										"adminUser",
										"queryUserList"
									]
								}
							},
							"response": []
						},
						{
							"name": "業務外務區域資訊",
							"request": {
								"method": "POST",
								"header": [],
								"url": {
									"raw": "{{URL}}/adminShptab/queryShpTabInfo?sellerFlag=1&shipArea=D06",
									"host": [
										"{{URL}}"
									],
									"path": [
										"adminShptab",
										"queryShpTabInfo"
									],
									"query": [
										{
											"key": "sellerFlag",
											"value": "1"
										},
										{
											"key": "shipArea",
											"value": "D06"
										}
									]
								}
							},
							"response": []
						}
					]
				},
				{
					"name": "授權設定",
					"item": [
						{
							"name": "權限設定總攬",
							"request": {
								"method": "POST",
								"header": [],
								"url": {
									"raw": "{{URL}}/adminRole/auth",
									"host": [
										"{{URL}}"
									],
									"path": [
										"adminRole",
										"auth"
									]
								}
							},
							"response": []
						},
						{
							"name": "角色許可權控制",
							"request": {
								"method": "POST",
								"header": [],
								"url": {
									"raw": "{{URL}}/adminMenu/getMenuListByType/10",
									"host": [
										"{{URL}}"
									],
									"path": [
										"adminMenu",
										"getMenuListByType",
										"10"
									]
								}
							},
							"response": []
						}
					]
				},
				{
					"name": "業務外務區域",
					"item": [
						{
							"name": "業務外務維護人員基本資料使用者資訊清單",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"limit\" : 15,\r\n    \"page\" : 1,\r\n    \"pageType\" : 0,\r\n    \"status\" : 1\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{URL}}/adminCSeller/querySellerList",
									"host": [
										"{{URL}}"
									],
									"path": [
										"adminCSeller",
										"querySellerList"
									]
								}
							},
							"response": []
						}
					]
				}
			]
		},
		{
			"name": "#CRM - 客戶基本資料",
			"item": [
				{
					"name": "角色授權",
					"item": [
						{
							"name": "角色查询",
							"request": {
								"method": "POST",
								"header": [],
								"url": {
									"raw": "{{URL}}/adminRole/getAllRoleList",
									"host": [
										"{{URL}}"
									],
									"path": [
										"adminRole",
										"getAllRoleList"
									]
								}
							},
							"response": []
						},
						{
							"name": "查詢登入人員資料",
							"request": {
								"method": "POST",
								"header": [
									{
										"key": "",
										"value": "",
										"type": "text",
										"disabled": true
									}
								],
								"body": {
									"mode": "raw",
									"raw": "",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{URL}}/adminUser/queryLoginUser",
									"host": [
										"{{URL}}"
									],
									"path": [
										"adminUser",
										"queryLoginUser"
									]
								}
							},
							"response": []
						},
						{
							"name": "根據用戶ID獲取用戶",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "[\r\n    14795, 14860\r\n]",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{URL}}/adminUser/queryUserByIds",
									"host": [
										"{{URL}}"
									],
									"path": [
										"adminUser",
										"queryUserByIds"
									]
								}
							},
							"response": []
						}
					]
				},
				{
					"name": "報表相關",
					"item": [
						{
							"name": "查詢Excel匯入筆數",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "formdata",
									"formdata": [
										{
											"key": "messageId",
											"value": "4209",
											"type": "default"
										}
									]
								},
								"url": {
									"raw": "{{URL}}/adminMessage/queryImportNum",
									"host": [
										"{{URL}}"
									],
									"path": [
										"adminMessage",
										"queryImportNum"
									]
								}
							},
							"response": []
						},
						{
							"name": "查詢Excel匯入資訊",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "formdata",
									"formdata": [
										{
											"key": "messageId",
											"value": "4210",
											"type": "default"
										}
									]
								},
								"url": {
									"raw": "{{URL}}/adminMessage/queryImportInfo",
									"host": [
										"{{URL}}"
									],
									"path": [
										"adminMessage",
										"queryImportInfo"
									],
									"query": [
										{
											"key": "",
											"value": "4209",
											"disabled": true
										}
									]
								}
							},
							"response": []
						},
						{
							"name": "錯誤訊息下載",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "formdata",
									"formdata": [
										{
											"key": "messageId",
											"value": "4210",
											"type": "default"
										}
									]
								},
								"url": {
									"raw": "{{URL}}/adminMessage/downImportError",
									"host": [
										"{{URL}}"
									],
									"path": [
										"adminMessage",
										"downImportError"
									]
								}
							},
							"response": []
						},
						{
							"name": "郵遞區號匯入模板下載",
							"request": {
								"method": "POST",
								"header": [],
								"url": {
									"raw": "{{URL}}/adminZiptab/downloadExcel",
									"host": [
										"{{URL}}"
									],
									"path": [
										"adminZiptab",
										"downloadExcel"
									]
								}
							},
							"response": []
						},
						{
							"name": "測試 (Excel樣板) 產製報表",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "formdata",
									"formdata": [
										{
											"key": "file",
											"type": "file",
											"src": "/C:/Users/11003221/Desktop/test.xls"
										}
									]
								},
								"url": {
									"raw": "{{URL}}/crmCall/genRpt",
									"host": [
										"{{URL}}"
									],
									"path": [
										"crmCall",
										"genRpt"
									]
								}
							},
							"response": []
						},
						{
							"name": "送貨地址匯入模板下載",
							"request": {
								"method": "POST",
								"header": [],
								"url": {
									"raw": "{{URL}}/crmCSadr/downloadExcel",
									"host": [
										"{{URL}}"
									],
									"path": [
										"crmCSadr",
										"downloadExcel"
									]
								}
							},
							"response": []
						},
						{
							"name": "(匯入) 送貨地址樣板",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "formdata",
									"formdata": [
										{
											"key": "file",
											"type": "file",
											"src": "/C:/Users/11003221/Desktop/匯入資料.xls"
										},
										{
											"key": "ownerUserId",
											"value": "14795",
											"type": "text"
										},
										{
											"key": "customerId",
											"value": "1268",
											"type": "default"
										},
										{
											"key": "customerNo",
											"value": "A001712",
											"type": "default"
										}
									]
								},
								"url": {
									"raw": "{{URL}}/crmCSadr/uploadExcel",
									"host": [
										"{{URL}}"
									],
									"path": [
										"crmCSadr",
										"uploadExcel"
									]
								}
							},
							"response": []
						},
						{
							"name": "客戶基本資料 - (Excel 模板下載) 送貨地址匯入",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "formdata",
									"formdata": [
										{
											"key": "file",
											"type": "file",
											"src": [],
											"disabled": true
										}
									]
								},
								"url": {
									"raw": "{{URL}}/crmCSadr/downloadExcel",
									"host": [
										"{{URL}}"
									],
									"path": [
										"crmCSadr",
										"downloadExcel"
									]
								}
							},
							"response": []
						},
						{
							"name": "客戶基本資料 - (Excel 匯入) 送貨地址",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "formdata",
									"formdata": [
										{
											"key": "file",
											"type": "file",
											"src": "/C:/Users/11003221/Desktop/csadr_import.xls"
										},
										{
											"key": "ownerUserId",
											"value": "14786",
											"type": "text"
										},
										{
											"key": "customerId",
											"value": "1268",
											"type": "text"
										},
										{
											"key": "customerNo",
											"value": "A001712",
											"type": "text"
										},
										{
											"key": "repeatHandling",
											"value": "1",
											"type": "text",
											"disabled": true
										}
									]
								},
								"url": {
									"raw": "{{URL}}/crmCSadr/uploadExcel",
									"host": [
										"{{URL}}"
									],
									"path": [
										"crmCSadr",
										"uploadExcel"
									]
								}
							},
							"response": []
						},
						{
							"name": "郵遞區號樣板下載",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "formdata",
									"formdata": [
										{
											"key": "token",
											"value": "1a76ac4fc3004ea4b49a44c9fb96fd9b",
											"type": "text"
										}
									]
								},
								"url": {
									"raw": "{{URL}}/adminZiptab/downExcel",
									"host": [
										"{{URL}}"
									],
									"path": [
										"adminZiptab",
										"downExcel"
									]
								}
							},
							"response": []
						},
						{
							"name": "郵遞區號匯出(all)",
							"request": {
								"method": "POST",
								"header": [
									{
										"key": "Content-Disposition",
										"value": "attachment;filename=zipInfo.xls",
										"type": "text"
									},
									{
										"key": "",
										"value": "",
										"type": "text",
										"disabled": true
									}
								],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"searchCondition\":\"洲美街\"\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{URL}}/adminZiptab/allExportExcel",
									"host": [
										"{{URL}}"
									],
									"path": [
										"adminZiptab",
										"allExportExcel"
									]
								}
							},
							"response": []
						}
					]
				},
				{
					"name": "活動跟進",
					"item": [
						{
							"name": "活動跟進分頁查詢",
							"event": [
								{
									"listen": "test",
									"script": {
										"exec": [
											""
										],
										"type": "text/javascript"
									}
								}
							],
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"activityType\" : 2,\r\n    \"activityTypeId\" : 538,\r\n    \"page\": 1\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{URL}}/crmActivity/getCrmActivityPageList",
									"host": [
										"{{URL}}"
									],
									"path": [
										"crmActivity",
										"getCrmActivityPageList"
									]
								}
							},
							"response": []
						}
					]
				},
				{
					"name": "儀表盤 - 人員結構",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "{{URL}}/adminUser/queryChildUserId?userId=14795",
							"host": [
								"{{URL}}"
							],
							"path": [
								"adminUser",
								"queryChildUserId"
							],
							"query": [
								{
									"key": "userId",
									"value": "14795"
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "郵遞區號(全)",
					"request": {
						"method": "POST",
						"header": [],
						"url": {
							"raw": "{{URL}}/adminZiptab/queryAllZipName",
							"host": [
								"{{URL}}"
							],
							"path": [
								"adminZiptab",
								"queryAllZipName"
							]
						}
					},
					"response": []
				},
				{
					"name": "郵遞區號(條件查詢)",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"zipCode\":\"42152\",\r\n    \"zipName\":\"臺中市后里區\",\r\n    \"roadName\":\"后科路２段\"\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "{{URL}}/adminZiptab/queryZipInfo",
							"host": [
								"{{URL}}"
							],
							"path": [
								"adminZiptab",
								"queryZipInfo"
							]
						}
					},
					"response": []
				},
				{
					"name": "群組比價 - 加入群組功能",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"parentCustomerId\": 773,\r\n    \"batchChildCustomerId\": \"771,772\"\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "{{URL}}/crmGroups/add",
							"host": [
								"{{URL}}"
							],
							"path": [
								"crmGroups",
								"add"
							]
						}
					},
					"response": []
				},
				{
					"name": "群組比價 - 移除群組成員",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"customerId\": 773\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "{{URL}}/crmGroups/delete",
							"host": [
								"{{URL}}"
							],
							"path": [
								"crmGroups",
								"delete"
							]
						}
					},
					"response": []
				},
				{
					"name": "客戶基本資料 - ById",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "{{URL}}/crmCustomer/queryById/836",
							"host": [
								"{{URL}}"
							],
							"path": [
								"crmCustomer",
								"queryById",
								"836"
							]
						}
					},
					"response": []
				},
				{
					"name": "客戶基本資料 - 公司組織",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"customerId\":814\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "{{URL}}/crmCustomer/queryHeadOffice",
							"host": [
								"{{URL}}"
							],
							"path": [
								"crmCustomer",
								"queryHeadOffice"
							]
						}
					},
					"response": []
				},
				{
					"name": "群組比價功能",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"customerId\": 773\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "{{URL}}/crmGroups/queryGroupsList",
							"host": [
								"{{URL}}"
							],
							"path": [
								"crmGroups",
								"queryGroupsList"
							]
						}
					},
					"response": []
				},
				{
					"name": "查詢送貨地址",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"customerId\" : 951,\r\n    \"page\" : 1,\r\n    \"limit\" : 15,\r\n    \"pageType\" : 1\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "{{URL}}/crmCSadr/queryCSadrs",
							"host": [
								"{{URL}}"
							],
							"path": [
								"crmCSadr",
								"queryCSadrs"
							]
						}
					},
					"response": []
				},
				{
					"name": "業績分配查詢",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"customerId\":788\r\n}\r\n",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "{{URL}}/crmCSSal/getSaleRate/788",
							"host": [
								"{{URL}}"
							],
							"path": [
								"crmCSSal",
								"getSaleRate",
								"788"
							]
						}
					},
					"response": []
				},
				{
					"name": "業績分配儲存",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"customerId\": 788,\r\n    \"customerNo\": \"A001632\",\r\n    \"list\" : [\r\n        {\r\n            \"csellerId\": 13,\r\n            \"sellerArea\":\"FA\",\r\n            \"mtnSaleRate\": 50,\r\n            \"saleRate\": 50\r\n        },\r\n        {\r\n            \"csellerId\": 15,\r\n            \"sellerArea\":\"K6\",\r\n            \"mtnSaleRate\": 50,\r\n            \"saleRate\": 50\r\n        }\r\n    ]\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "{{URL}}/crmCSSal/save",
							"host": [
								"{{URL}}"
							],
							"path": [
								"crmCSSal",
								"save"
							]
						}
					},
					"response": []
				},
				{
					"name": "新增送貨地址",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"action\" : \"save\",\r\n    \"customerId\" : 787,\r\n    \"customerNo\" : \"AI1100A\",\r\n    \"list\" : [{\r\n       \"cargoElevator\": \"Y\",\r\n       \"deliName\": \"佳能國際股份有限公司\",\r\n       \"deliTel\": \"02-8763658#3518\",\r\n       \"deliZip\": \"11070\",\r\n       \"offdutyTime\": \"1700\",\r\n       \"ondutyTime1\": \"0900\",\r\n       \"ondutyTime2\": \"1200\",\r\n       \"poContact\": \"林美惠\",\r\n       \"shipArea\": \"AA\"\r\n    }]\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "{{URL}}/crmCSadr/save",
							"host": [
								"{{URL}}"
							],
							"path": [
								"crmCSadr",
								"save"
							]
						}
					},
					"response": []
				},
				{
					"name": "外務區域單筆資訊",
					"request": {
						"method": "POST",
						"header": [],
						"url": {
							"raw": "{{URL}}/adminShptab/queryShpTabInfo?sellerFlag=1&shipArea=GSDG",
							"host": [
								"{{URL}}"
							],
							"path": [
								"adminShptab",
								"queryShpTabInfo"
							],
							"query": [
								{
									"key": "sellerFlag",
									"value": "1"
								},
								{
									"key": "shipArea",
									"value": "GSDG"
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "送貨地址單筆資訊",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "[81396]",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "{{URL}}/crmCSadr/queryCSadrByIds",
							"host": [
								"{{URL}}"
							],
							"path": [
								"crmCSadr",
								"queryCSadrByIds"
							]
						}
					},
					"response": []
				},
				{
					"name": "送貨地址單筆資訊 Copy",
					"request": {
						"method": "POST",
						"header": [],
						"url": {
							"raw": "{{URL}}/crmField/queryCrmFields",
							"host": [
								"{{URL}}"
							],
							"path": [
								"crmField",
								"queryCrmFields"
							]
						}
					},
					"response": []
				},
				{
					"name": "客戶基本資料 - 自訂義欄位查詢",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "urlencoded",
							"urlencoded": []
						},
						"url": {
							"raw": "{{URL}}/crmField/queryFields",
							"host": [
								"{{URL}}"
							],
							"path": [
								"crmField",
								"queryFields"
							]
						}
					},
					"response": []
				},
				{
					"name": "新增業務外務人員維護資料",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"sellerId\" : 14795,\r\n    \"deptId\" : \"A\",\r\n    \"overGp\" : 1000,\r\n    \"overSalAmt\" : 2000,\r\n    \"modifyDate\" : \"011/07/14\",\r\n    \"modifyTime\" : \"15:50:20\",\r\n    \"bossId\" : 14786,\r\n    \"leave_flag\":\"Y-在職\"\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "{{URL}}/crmCSellerTab/add",
							"host": [
								"{{URL}}"
							],
							"path": [
								"crmCSellerTab",
								"add"
							]
						}
					},
					"response": []
				},
				{
					"name": "機構組織批量歸屬",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"parentCustomerId\": 534,\r\n    \"uniformNo\":\"04822794\"\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "{{URL}}/crmCustomer/querySameUniformOffice",
							"host": [
								"{{URL}}"
							],
							"path": [
								"crmCustomer",
								"querySameUniformOffice"
							]
						}
					},
					"response": []
				},
				{
					"name": "查詢客戶基本資料分頁數據",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n  \"label\": 2,\r\n  \"limit\": 10,\r\n  \"page\": 1\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "{{URL}}/crmCustomer/queryPageList",
							"host": [
								"{{URL}}"
							],
							"path": [
								"crmCustomer",
								"queryPageList"
							]
						}
					},
					"response": []
				},
				{
					"name": "重建CrmES",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"parentCustomerId\": 534,\r\n    \"uniformNo\":\"04822794\"\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "{{URL}}/crmCustomer/rees",
							"host": [
								"{{URL}}"
							],
							"path": [
								"crmCustomer",
								"rees"
							]
						}
					},
					"response": []
				},
				{
					"name": "查詢該客戶負責之業務員資料",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "formdata",
							"formdata": [
								{
									"key": "customerId",
									"value": "787",
									"type": "text"
								}
							]
						},
						"url": {
							"raw": "{{URL}}/crmCustomer/queryCustomerCssal",
							"host": [
								"{{URL}}"
							],
							"path": [
								"crmCustomer",
								"queryCustomerCssal"
							]
						}
					},
					"response": []
				},
				{
					"name": "查詢客戶簡易資料",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "[787, 786, 1308, 1308, 1308, 1298, 1308, 896, 896, 1308, 896, 786, 957, 787, 1288]",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "{{URL}}/crmCustomer/querySimpleEntity",
							"host": [
								"{{URL}}"
							],
							"path": [
								"crmCustomer",
								"querySimpleEntity"
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "#EXAMINE 審批流程模組",
			"item": [
				{
					"name": "審批服務",
					"item": [
						{
							"name": "查詢審批可設置的字串欄位",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "formdata",
									"formdata": [
										{
											"key": "label",
											"value": "17",
											"type": "text"
										}
									]
								},
								"url": {
									"raw": "{{URL}}/examines/queryField",
									"host": [
										"{{URL}}"
									],
									"path": [
										"examines",
										"queryField"
									]
								}
							},
							"response": []
						},
						{
							"name": "查詢審批模組審批條件",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"label\": 7,\r\n    \"recordId\": null,\r\n    \"examineId\": null\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{URL}}/examines/previewFiledName",
									"host": [
										"{{URL}}"
									],
									"path": [
										"examines",
										"previewFiledName"
									]
								}
							},
							"response": []
						},
						{
							"name": "查詢全部審批流程列表",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"label\":0,\r\n    \"limit\" : 10,\r\n    \"page\" : 1\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{URL}}/examines/queryList",
									"host": [
										"{{URL}}"
									],
									"path": [
										"examines",
										"queryList"
									]
								}
							},
							"response": []
						},
						{
							"name": "查配置流程",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "formdata",
									"formdata": [
										{
											"key": "examineId",
											"value": "1073064",
											"type": "text"
										}
									]
								},
								"url": {
									"raw": "{{URL}}/examines/queryExamineFlow",
									"host": [
										"{{URL}}"
									],
									"path": [
										"examines",
										"queryExamineFlow"
									]
								}
							},
							"response": []
						},
						{
							"name": "審批資訊查詢",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "formdata",
									"formdata": [
										{
											"key": "recordId",
											"value": "1000461",
											"type": "text"
										}
									]
								},
								"url": {
									"raw": "{{URL}}/examineRecord/queryExamineRecordInfo",
									"host": [
										"{{URL}}"
									],
									"path": [
										"examineRecord",
										"queryExamineRecordInfo"
									]
								}
							},
							"response": []
						},
						{
							"name": "審批紀錄清單",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "formdata",
									"formdata": [
										{
											"key": "recordId",
											"value": "1000528",
											"type": "text"
										},
										{
											"key": "ownerUserId",
											"value": "14795",
											"type": "text"
										}
									]
								},
								"url": {
									"raw": "{{URL}}/examineRecord/queryExamineRecordList",
									"host": [
										"{{URL}}"
									],
									"path": [
										"examineRecord",
										"queryExamineRecordList"
									]
								}
							},
							"response": []
						},
						{
							"name": "feign審批紀錄清單查詢",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "formdata",
									"formdata": [
										{
											"key": "recordId",
											"value": "1000528",
											"type": "text"
										}
									]
								},
								"url": {
									"raw": "{{URL}}/examineRecord/queryExamineRecords",
									"host": [
										"{{URL}}"
									],
									"path": [
										"examineRecord",
										"queryExamineRecords"
									]
								}
							},
							"response": []
						}
					]
				}
			]
		},
		{
			"name": "#JXC - 進銷存管理",
			"item": [
				{
					"name": "基本欄位處理",
					"item": [
						{
							"name": "活動跟進",
							"item": [
								{
									"name": "活動跟進分頁查詢",
									"event": [
										{
											"listen": "test",
											"script": {
												"exec": [
													""
												],
												"type": "text/javascript"
											}
										}
									],
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "raw",
											"raw": "{\r\n    \"activityType\" : 2,\r\n    \"activityTypeId\" : 12622,\r\n    \"page\": 1\r\n}",
											"options": {
												"raw": {
													"language": "json"
												}
											}
										},
										"url": {
											"raw": "{{URL}}/jxcActivity/getJxcActivityPageList",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcActivity",
												"getJxcActivityPageList"
											]
										}
									},
									"response": []
								},
								{
									"name": "新增活動跟進紀錄",
									"event": [
										{
											"listen": "test",
											"script": {
												"exec": [
													""
												],
												"type": "text/javascript"
											}
										}
									],
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "raw",
											"raw": "{\r\n    \"activityType\" : 2,\r\n    \"activityTypeId\" : 14720,\r\n    \"batchId\" : \"69edbe1940634d5ab64b1fa57e42eec1\",\r\n    \"content\" : \"test\"\r\n}",
											"options": {
												"raw": {
													"language": "json"
												}
											}
										},
										"url": {
											"raw": "{{URL}}/jxcActivity/addJxcActivityRecord",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcActivity",
												"addJxcActivityRecord"
											]
										}
									},
									"response": []
								},
								{
									"name": "更新活動跟進紀錄",
									"event": [
										{
											"listen": "test",
											"script": {
												"exec": [
													""
												],
												"type": "text/javascript"
											}
										}
									],
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "raw",
											"raw": "{\r\n    \"activityId\" : 1,\r\n    \"activityType\" : 2,\r\n    \"activityTypeId\" : 14720,\r\n    \"batchId\" : \"69edbe1940634d5ab64b1fa57e42eec1\",\r\n    \"content\" : \"變更活動紀錄內容值\"\r\n}",
											"options": {
												"raw": {
													"language": "json"
												}
											}
										},
										"url": {
											"raw": "{{URL}}/jxcActivity/updateActivityRecord",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcActivity",
												"updateActivityRecord"
											]
										}
									},
									"response": []
								}
							]
						},
						{
							"name": "查詢進銷存字段表頭",
							"request": {
								"method": "POST",
								"header": [],
								"url": {
									"raw": "{{URL}}/jxcField/queryListHead/:label",
									"host": [
										"{{URL}}"
									],
									"path": [
										"jxcField",
										"queryListHead",
										":label"
									],
									"variable": [
										{
											"key": "label",
											"value": "19"
										}
									]
								}
							},
							"response": []
						},
						{
							"name": "查詢進銷存詳情字段",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "formdata",
									"formdata": [
										{
											"key": "id",
											"value": "89",
											"type": "text"
										},
										{
											"key": "label",
											"value": "5",
											"type": "text"
										}
									]
								},
								"url": {
									"raw": "{{URL}}/jxcField/information/:label",
									"host": [
										"{{URL}}"
									],
									"path": [
										"jxcField",
										"information",
										":label"
									],
									"variable": [
										{
											"key": "label",
											"value": "5"
										}
									]
								}
							},
							"response": []
						},
						{
							"name": "查詢進銷存欄位",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "formdata",
									"formdata": [
										{
											"key": "id",
											"value": "1",
											"type": "text",
											"disabled": true
										},
										{
											"key": "label",
											"value": "5",
											"type": "text"
										}
									]
								},
								"url": {
									"raw": "{{URL}}/jxcField/queryField/:label",
									"host": [
										"{{URL}}"
									],
									"path": [
										"jxcField",
										"queryField",
										":label"
									],
									"variable": [
										{
											"key": "label",
											"value": "5"
										}
									]
								}
							},
							"response": []
						},
						{
							"name": "查詢進銷存分頁數據",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n  \"dataAuth\": true,\r\n  \"label\": 5,\r\n  \"limit\": 15,\r\n  \"order\": 0,\r\n  \"page\": 1,\r\n  \"pageType\": 0,\r\n  \"sceneId\": 0,\r\n  \"search\": \"\",\r\n  \"searchList\": [\r\n    {\r\n      \"formType\": \"\",\r\n      \"name\": \"\",\r\n      \"type\": 0,\r\n      \"values\": [\r\n        \"string\"\r\n      ]\r\n    }\r\n  ],\r\n  \"sortField\": \"\"\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{URL}}/jxcField/queryPageList/:label",
									"host": [
										"{{URL}}"
									],
									"path": [
										"jxcField",
										"queryPageList",
										":label"
									],
									"variable": [
										{
											"key": "label",
											"value": "19"
										}
									]
								}
							},
							"response": []
						}
					]
				},
				{
					"name": "採購管理",
					"item": [
						{
							"name": "供應商",
							"item": [
								{
									"name": "聯絡人",
									"item": [
										{
											"name": "查詢供應商聯絡人列表",
											"request": {
												"method": "POST",
												"header": [],
												"body": {
													"mode": "formdata",
													"formdata": [
														{
															"key": "supplierId",
															"value": "2",
															"type": "default"
														}
													]
												},
												"url": {
													"raw": "{{URL}}/jxcContacts/queryById",
													"host": [
														"{{URL}}"
													],
													"path": [
														"jxcContacts",
														"queryById"
													]
												}
											},
											"response": []
										},
										{
											"name": "保存供應商聯絡人列表",
											"request": {
												"method": "POST",
												"header": [],
												"body": {
													"mode": "raw",
													"raw": "[\r\n    {\r\n        \"contactsId\": 2,\r\n        \"supplierId\": 8,\r\n        \"post\": \"1\",\r\n        \"name\": \"林曉芬小姐\",\r\n        \"telephone\": \"27079866\",\r\n        \"fax\": \"27079693\",\r\n        \"email\": null,\r\n        \"zipCode\": \"106\",\r\n        \"address\": \"台北市大安區大安路一段169巷10號\",\r\n        \"remark\": \"\",\r\n        \"createUserId\": null,\r\n        \"createTime\": null,\r\n        \"updateUserId\": null,\r\n        \"updateTime\": null\r\n    },\r\n    {\r\n        \"contactsId\": 3,\r\n        \"supplierId\": 8,\r\n        \"post\": \"2\",\r\n        \"name\": \"蔡小姐\",\r\n        \"telephone\": \"27079866\",\r\n        \"fax\": \"27079693\",\r\n        \"email\": null,\r\n        \"zipCode\": \"106\",\r\n        \"address\": \"台北市大安區大安路一段169巷10號\",\r\n        \"remark\": \"\",\r\n        \"createUserId\": null,\r\n        \"createTime\": null,\r\n        \"updateUserId\": null,\r\n        \"updateTime\": null\r\n    },\r\n    {\r\n        \"contactsId\": 4,\r\n        \"supplierId\": 8,\r\n        \"post\": \"3\",\r\n        \"name\": \"黃小姐\",\r\n        \"telephone\": \"27079866\",\r\n        \"fax\": \"27079693\",\r\n        \"email\": null,\r\n        \"zipCode\": \"106\",\r\n        \"address\": \"台北市大安區大安路一段169巷10號\",\r\n        \"remark\": \"\",\r\n        \"createUserId\": null,\r\n        \"createTime\": null,\r\n        \"updateUserId\": null,\r\n        \"updateTime\": null\r\n    },\r\n    {\r\n        \"contactsId\": 5,\r\n        \"supplierId\": 8,\r\n        \"post\": \"4\",\r\n        \"name\": \"\",\r\n        \"telephone\": \"\",\r\n        \"fax\": \"\",\r\n        \"email\": null,\r\n        \"zipCode\": \"\",\r\n        \"address\": \"\",\r\n        \"remark\": \"\",\r\n        \"createUserId\": null,\r\n        \"createTime\": null,\r\n        \"updateUserId\": null,\r\n        \"updateTime\": null\r\n    },\r\n    {\r\n        \"contactsId\": 6,\r\n        \"supplierId\": 8,\r\n        \"post\": \"5\",\r\n        \"name\": \"\",\r\n        \"telephone\": \"\",\r\n        \"fax\": \"\",\r\n        \"email\": null,\r\n        \"zipCode\": \"\",\r\n        \"address\": \"\",\r\n        \"remark\": \"\",\r\n        \"createUserId\": null,\r\n        \"createTime\": null,\r\n        \"updateUserId\": null,\r\n        \"updateTime\": null\r\n    }\r\n]",
													"options": {
														"raw": {
															"language": "json"
														}
													}
												},
												"url": {
													"raw": "{{URL}}/jxcContacts/save",
													"host": [
														"{{URL}}"
													],
													"path": [
														"jxcContacts",
														"save"
													]
												}
											},
											"response": []
										}
									]
								},
								{
									"name": "基本資料",
									"item": [
										{
											"name": "供應商 - 查詢供應商代號是否重複是否重複",
											"event": [
												{
													"listen": "test",
													"script": {
														"exec": [
															""
														],
														"type": "text/javascript"
													}
												}
											],
											"request": {
												"method": "POST",
												"header": [],
												"body": {
													"mode": "raw",
													"raw": "{\r\n    \"supplierNo\" : \"a00CHL\",\r\n    \"uniformNo\" : \"04822794\"\r\n}",
													"options": {
														"raw": {
															"language": "json"
														}
													}
												},
												"url": {
													"raw": "{{URL}}/jxcSupplier/querySupplierNoIsExit",
													"host": [
														"{{URL}}"
													],
													"path": [
														"jxcSupplier",
														"querySupplierNoIsExit"
													]
												}
											},
											"response": []
										},
										{
											"name": "供應商 - 查詢統一編號是否重複",
											"event": [
												{
													"listen": "test",
													"script": {
														"exec": [
															""
														],
														"type": "text/javascript"
													}
												}
											],
											"request": {
												"method": "POST",
												"header": [],
												"body": {
													"mode": "raw",
													"raw": "{\r\n    \"supplierNo\" : \"a00CHL\",\r\n    \"uniformNo\" : \"04822794\"\r\n}",
													"options": {
														"raw": {
															"language": "json"
														}
													}
												},
												"url": {
													"raw": "{{URL}}/jxcSupplier/querySupplierNoByUniformNo",
													"host": [
														"{{URL}}"
													],
													"path": [
														"jxcSupplier",
														"querySupplierNoByUniformNo"
													]
												}
											},
											"response": []
										},
										{
											"name": "查詢詳情欄位名稱mapping id欄位值",
											"request": {
												"method": "POST",
												"header": [],
												"body": {
													"mode": "raw",
													"raw": "",
													"options": {
														"raw": {
															"language": "json"
														}
													}
												},
												"url": {
													"raw": "{{URL}}/jxcField/information/:label",
													"host": [
														"{{URL}}"
													],
													"path": [
														"jxcField",
														"information",
														":label"
													],
													"query": [
														{
															"key": "id",
															"value": "3",
															"disabled": true
														}
													],
													"variable": [
														{
															"key": "label",
															"value": "2"
														}
													]
												}
											},
											"response": []
										},
										{
											"name": "供貨產品 - 查詢字段其他表頭",
											"event": [
												{
													"listen": "test",
													"script": {
														"exec": [
															""
														],
														"type": "text/javascript"
													}
												}
											],
											"request": {
												"method": "POST",
												"header": [],
												"body": {
													"mode": "raw",
													"raw": "{\r\n    \"otherLable\" : 1\r\n}",
													"options": {
														"raw": {
															"language": "json"
														}
													}
												},
												"url": {
													"raw": "{{URL}}/jxcField/queryOtherListHead/:label",
													"host": [
														"{{URL}}"
													],
													"path": [
														"jxcField",
														"queryOtherListHead",
														":label"
													],
													"variable": [
														{
															"key": "label",
															"value": "1"
														}
													]
												}
											},
											"response": []
										},
										{
											"name": "查詢詳情表頭",
											"request": {
												"method": "POST",
												"header": [],
												"body": {
													"mode": "formdata",
													"formdata": [
														{
															"key": "id",
															"value": "15",
															"type": "text"
														}
													]
												},
												"url": {
													"raw": "{{URL}}/jxcSupplier/queryById/:label",
													"host": [
														"{{URL}}"
													],
													"path": [
														"jxcSupplier",
														"queryById",
														":label"
													],
													"variable": [
														{
															"key": "label",
															"value": "2"
														}
													]
												}
											},
											"response": []
										},
										{
											"name": "查詢分頁資訊 (比如. label：供應商 = 2, 場景：全部供應商 = 774)",
											"request": {
												"method": "POST",
												"header": [],
												"body": {
													"mode": "raw",
													"raw": "{\r\n    \"label\" : 2,\r\n    \"data\": {\r\n        \"sceneId\":774,\r\n        \"label\":2,\r\n        \"limit\" : 15,\r\n        \"page\" : 1\r\n    }\r\n}",
													"options": {
														"raw": {
															"language": "json"
														}
													}
												},
												"url": {
													"raw": "{{URL}}/jxcField/queryPageList/2",
													"host": [
														"{{URL}}"
													],
													"path": [
														"jxcField",
														"queryPageList",
														"2"
													]
												}
											},
											"response": []
										},
										{
											"name": "查詢模塊字段列表 (比如.供應商 = 2)",
											"request": {
												"method": "POST",
												"header": [],
												"url": {
													"raw": "{{URL}}/jxcField/queryListHead/2",
													"host": [
														"{{URL}}"
													],
													"path": [
														"jxcField",
														"queryListHead",
														"2"
													]
												}
											},
											"response": []
										},
										{
											"name": "查詢場景 (比如.供應商 = 2)",
											"request": {
												"method": "POST",
												"header": [],
												"body": {
													"mode": "raw",
													"raw": "",
													"options": {
														"raw": {
															"language": "json"
														}
													}
												},
												"url": {
													"raw": "{{URL}}/jxcScene/queryScene/2",
													"host": [
														"{{URL}}"
													],
													"path": [
														"jxcScene",
														"queryScene",
														"2"
													]
												}
											},
											"response": []
										},
										{
											"name": "查詢供應商頁面內容數量",
											"request": {
												"method": "POST",
												"header": [],
												"body": {
													"mode": "formdata",
													"formdata": [
														{
															"key": "id",
															"value": "120",
															"type": "text"
														}
													]
												},
												"url": {
													"raw": "{{URL}}/jxcSupplier/num",
													"host": [
														"{{URL}}"
													],
													"path": [
														"jxcSupplier",
														"num"
													]
												}
											},
											"response": []
										},
										{
											"name": "更新 供應商基本資料",
											"request": {
												"method": "POST",
												"header": [],
												"body": {
													"mode": "raw",
													"raw": "{\r\n    \"entity\": {\r\n        \"abbrev\": \"\",\r\n        \"apAmt\": 10000,\r\n        \"bankAcnt\": \"15010019181\",\r\n        \"bankAcntName\": \"捷元股份有限公司\",\r\n        \"bankId\": \"95562\",\r\n        \"batchId\": \"2ff1d994a47445ca9359701b1dd192fa\",\r\n        \"closeDd\": 26,\r\n        \"coAddr\": \"\",\r\n        \"creditLmt\": 250000,\r\n        \"fax\": \"\",\r\n        \"insideFlag\": \"Y\",\r\n        \"noteDd\": 20,\r\n        \"offdutyTime\": \"\",\r\n        \"ondutyTime1\": \"\",\r\n        \"ondutyTime2\": \"\",\r\n        \"ownerUserId\": 14786,\r\n        \"payType\": \"2\",\r\n        \"remark\": \"測試資料財務資料寫入\",\r\n        \"stopFlag\": \"2\",\r\n        \"supplierEngName\": \"test\",\r\n        \"supplierFile\": \"\",\r\n        \"supplierId\": 2,\r\n        \"supplierName\": \"亨徠\",\r\n        \"supplierNo\": \"亨徠\",\r\n        \"taxFlag\": \"2\",\r\n        \"tel\": \"\",\r\n        \"uniformNo\": \"\",\r\n        \"zipCode\": \"\"\r\n    },\r\n    \"field\": []\r\n}",
													"options": {
														"raw": {
															"language": "json"
														}
													}
												},
												"url": {
													"raw": "{{URL}}/jxcSupplier/addOrUpdate/update",
													"host": [
														"{{URL}}"
													],
													"path": [
														"jxcSupplier",
														"addOrUpdate",
														"update"
													]
												}
											},
											"response": []
										}
									]
								},
								{
									"name": "工廠地址",
									"item": [
										{
											"name": "查詢供應商工廠地址",
											"request": {
												"method": "POST",
												"header": [],
												"body": {
													"mode": "raw",
													"raw": "{\r\n    \"supplierId\" : 15,\r\n    \"page\" : 1,\r\n    \"limit\" : 15,\r\n    \"pageType\" : 1\r\n}",
													"options": {
														"raw": {
															"language": "json"
														}
													}
												},
												"url": {
													"raw": "{{URL}}/jxcSPadr/querySPadrs",
													"host": [
														"{{URL}}"
													],
													"path": [
														"jxcSPadr",
														"querySPadrs"
													]
												}
											},
											"response": []
										}
									]
								},
								{
									"name": "銀行分行",
									"item": [
										{
											"name": "分頁查詢銀行分行",
											"request": {
												"method": "POST",
												"header": [],
												"body": {
													"mode": "raw",
													"raw": "{\r\n    \"page\" : 1,\r\n    \"limit\" : 15,\r\n    \"pageType\" : 1\r\n}",
													"options": {
														"raw": {
															"language": "json"
														}
													}
												},
												"url": {
													"raw": "{{URL}}/jxcCBKtab/queryList",
													"host": [
														"{{URL}}"
													],
													"path": [
														"jxcCBKtab",
														"queryList"
													]
												}
											},
											"response": []
										}
									]
								}
							]
						},
						{
							"name": "採購訂單匯出PDF",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "formdata",
									"formdata": [
										{
											"key": "id",
											"value": "124",
											"type": "text"
										}
									]
								},
								"url": {
									"raw": "{{URL}}/jxcPurchase/exportPdf",
									"host": [
										"{{URL}}"
									],
									"path": [
										"jxcPurchase",
										"exportPdf"
									]
								}
							},
							"response": []
						}
					]
				},
				{
					"name": "會計管理",
					"item": [
						{
							"name": "(查詢 + 條件)基本資料分頁列表",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"searchCondition\" : \"618A2012\"\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{URL}}/jxcCGLtab/queryList",
									"host": [
										"{{URL}}"
									],
									"path": [
										"jxcCGLtab",
										"queryList"
									]
								}
							},
							"response": []
						},
						{
							"name": "(保存)會計科目代號",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"glId\":null,\r\n    \"glNo\": \"618A2012\",\r\n    \"glName\": \"Test\",\r\n    \"dC\": \"D\",\r\n    \"bI\": \"I\",\r\n    \"gldtlFlag\":\"Y\",\r\n    \"acntFlag\":\"N\",\r\n    \"deptFlag\":\"N\",\r\n    \"groupFlag\":\"Y\",\r\n    \"groupTrial\":\"Y\"\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{URL}}/jxcCGLtab/add",
									"host": [
										"{{URL}}"
									],
									"path": [
										"jxcCGLtab",
										"add"
									]
								}
							},
							"response": []
						},
						{
							"name": "(更新)會計科目代號",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"glId\":373,\r\n    \"glNo\": \"618A2012\",\r\n    \"glName\": \"Test\",\r\n    \"dC\": \"D\",\r\n    \"bI\": \"I\",\r\n    \"gldtlFlag\":\"Y\",\r\n    \"acntFlag\":\"Y\",\r\n    \"deptFlag\":\"Y\",\r\n    \"groupFlag\":\"N\",\r\n    \"groupTrial\":\"N\"\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{URL}}/jxcCGLtab/update",
									"host": [
										"{{URL}}"
									],
									"path": [
										"jxcCGLtab",
										"update"
									]
								}
							},
							"response": []
						},
						{
							"name": "(刪除)會計科目代號",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"glId\":372\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{URL}}/jxcCGLtab/delete",
									"host": [
										"{{URL}}"
									],
									"path": [
										"jxcCGLtab",
										"delete"
									]
								}
							},
							"response": []
						}
					]
				},
				{
					"name": "產品管理",
					"item": [
						{
							"name": "查詢(ALL)產品主檔",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"label\": 1,\r\n    \"searchList\": [\r\n        {\r\n            \"formType\": \"text\",\r\n            \"type\": 1,\r\n            \"name\": \"product_ishelf\",\r\n            \"values\": [\r\n                1\r\n            ]\r\n        }\r\n    ],\r\n    \"page\": 3,\r\n    \"limit\": 10\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{URL}}/jxcField/queryPageList/:label",
									"host": [
										"{{URL}}"
									],
									"path": [
										"jxcField",
										"queryPageList",
										":label"
									],
									"variable": [
										{
											"key": "label",
											"value": "1"
										}
									]
								}
							},
							"response": []
						},
						{
							"name": "查詢(客戶曾購買)產品主檔",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"label\": 1,\r\n    \"searchList\": [\r\n        {\r\n            \"formType\": \"text\",\r\n            \"type\": 1,\r\n            \"name\": \"product_ishelf\",\r\n            \"values\": [\r\n                1\r\n            ]\r\n        }\r\n    ],\r\n    \"page\": 1,\r\n    \"limit\": 10,\r\n    \"customerId\": 979,\r\n    \"customerType\": \"N\"\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{URL}}/jxcField/queryPageList/:label",
									"host": [
										"{{URL}}"
									],
									"path": [
										"jxcField",
										"queryPageList",
										":label"
									],
									"variable": [
										{
											"key": "label",
											"value": "1"
										}
									]
								}
							},
							"response": []
						},
						{
							"name": "查詢產品品牌",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"searchCondition\" : \"C\"\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{URL}}/jxcBndtb/queryList",
									"host": [
										"{{URL}}"
									],
									"path": [
										"jxcBndtb",
										"queryList"
									]
								}
							},
							"response": []
						},
						{
							"name": "新增產品品牌",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"brandCode\" : 1222\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{URL}}/jxcBndtb/add",
									"host": [
										"{{URL}}"
									],
									"path": [
										"jxcBndtb",
										"add"
									]
								}
							},
							"response": []
						},
						{
							"name": "修改產品品牌",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"brandId\" : 692,\r\n    \"brandCode\" : \"1222\",\r\n    \"brandName\" : \"test\"\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{URL}}/jxcBndtb/update",
									"host": [
										"{{URL}}"
									],
									"path": [
										"jxcBndtb",
										"update"
									]
								}
							},
							"response": []
						},
						{
							"name": "刪除產品品牌",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"brandId\" : 687\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{URL}}/jxcBndtb/delete",
									"host": [
										"{{URL}}"
									],
									"path": [
										"jxcBndtb",
										"delete"
									]
								}
							},
							"response": []
						},
						{
							"name": "查詢產品品牌清單列表",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"brandId\": null,\r\n    \"searchCondition\": null\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{URL}}/jxcBndtb/queryList",
									"host": [
										"{{URL}}"
									],
									"path": [
										"jxcBndtb",
										"queryList"
									]
								}
							},
							"response": []
						},
						{
							"name": "新增產品類別",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"itemType\" : \"test2233\",\r\n    \"typeName\" : \"tttt\"\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{URL}}/jxcProductTptab/add",
									"host": [
										"{{URL}}"
									],
									"path": [
										"jxcProductTptab",
										"add"
									]
								}
							},
							"response": []
						},
						{
							"name": "查詢銀行分行資料",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"searchCondition\" : \"一銀\"\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{URL}}/jxcCBKtab/queryList",
									"host": [
										"{{URL}}"
									],
									"path": [
										"jxcCBKtab",
										"queryList"
									]
								}
							},
							"response": []
						},
						{
							"name": "新增銀行分行代號",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"bankNo\" : \"74223\",\r\n    \"bankName\" : \"一銀沙鹿分行\",\r\n    \"shortName\" : \"一銀沙鹿\",\r\n    \"bankTel\" : \"04 26621331\",\r\n    \"addr\" : \"台中縣沙鹿鎮中山路３５５號\",\r\n    \"exchDd\" : 5\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{URL}}/jxcCBKtab/add",
									"host": [
										"{{URL}}"
									],
									"path": [
										"jxcCBKtab",
										"add"
									]
								}
							},
							"response": []
						},
						{
							"name": "新增銀行分行代號 Copy",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"bankId\": 97655,\r\n    \"bankNo\": \"000\",\r\n    \"bankName\": \"中央銀行\",\r\n    \"shortName\": \"央行\",\r\n    \"bankTel\": \"02 23936161\",\r\n    \"addr\": \"台北市羅斯福路一段２號\",\r\n    \"exchDd\": \"0\",\r\n    \"createUserId\": 14787,\r\n    \"createUserName\": \"林朝碧\",\r\n    \"createTime\": \"2008-01-01 00:00:00\",\r\n    \"updateUserId\": 14804,\r\n    \"updateUserName\": \"江威宏\",\r\n    \"updateTime\": \"2022-02-09 11:50:12\"\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "{{URL}}/jxcCBKtab/update",
									"host": [
										"{{URL}}"
									],
									"path": [
										"jxcCBKtab",
										"update"
									]
								}
							},
							"response": []
						}
					]
				},
				{
					"name": "銷售管理",
					"item": [
						{
							"name": "報價單",
							"item": [
								{
									"name": "查詢報價單id",
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "formdata",
											"formdata": [
												{
													"key": "id",
													"value": "18",
													"type": "text"
												},
												{
													"key": "label",
													"value": "17",
													"type": "text"
												}
											]
										},
										"url": {
											"raw": "{{URL}}/jxcCsaqtn1/queryById/:label",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcCsaqtn1",
												"queryById",
												":label"
											],
											"variable": [
												{
													"key": "label",
													"value": "17"
												}
											]
										}
									},
									"response": []
								},
								{
									"name": "報價單新增",
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "raw",
											"raw": "{\r\n    \"entity\": {\r\n        \"saqtn1No\": \"\",\r\n        \"saqtnTime\": \"2022-04-18\",\r\n        \"coCode\": \"1\",\r\n        \"deptCode\": \"A\",\r\n        \"customerId\": \"1297\",\r\n        \"customerType\": \"N\",\r\n        \"contactsId\": 297,\r\n        \"validTime\": \"2022-04-25\",\r\n        \"remark\": \"\",\r\n        \"internalRemark\": \"\",\r\n        \"custPo\": \"\",\r\n        \"taxFlag\": \"1\",\r\n        \"creditBla\": 18597,\r\n        \"totalAmt\": 20001,\r\n        \"apAmt\": 21001,\r\n        \"plusTax\": 1000,\r\n        \"taxRate\": 5,\r\n        \"totalGp\": 20001,\r\n        \"discountFlag\": \"1\",\r\n        \"lastAr\": 0,\r\n        \"sendFlag\": \"N\",\r\n        \"guarantAmt\": 0,\r\n        \"astsnId\": \"\",\r\n        \"warehouseId\": \"1\",\r\n        \"beginTime\": \"\",\r\n        \"endTime\": \"\",\r\n        \"updateFlag\": \"A\"\r\n    },\r\n    \"field\": [],\r\n    \"jxcCsaqtn2List\": [\r\n        {\r\n            \"batchId\": \"\",\r\n            \"sortSeq\": 1,\r\n            \"productId\": 102,\r\n            \"productNumber\": 1,\r\n            \"saleProductPrice\": 20001,\r\n            \"salePrice\": 20001,\r\n            \"saleCost\": 0,\r\n            \"productDiscount\": 0,\r\n            \"productRemark\": \"\"\r\n        }\r\n    ]\r\n}",
											"options": {
												"raw": {
													"language": "json"
												}
											}
										},
										"url": {
											"raw": "{{URL}}/jxcCsaqtn1/addOrUpdate/:label",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcCsaqtn1",
												"addOrUpdate",
												":label"
											],
											"variable": [
												{
													"key": "label",
													"value": "delete"
												}
											]
										}
									},
									"response": []
								},
								{
									"name": "提交審核",
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "raw",
											"raw": "{\r\n    \"entity\": {\r\n        \"saqtn1Id\": 41,\r\n        \"saqtn1No\": \"1BA1140020\",\r\n        \"saqtnTime\": \"2022-04-18\",\r\n        \"coCode\": \"1\",\r\n        \"deptCode\": \"A\",\r\n        \"customerId\": \"1297\",\r\n        \"customerType\": \"N\",\r\n        \"contactsId\": 297,\r\n        \"validTime\": \"2022-04-25\",\r\n        \"remark\": \"\",\r\n        \"internalRemark\": \"\",\r\n        \"custPo\": \"\",\r\n        \"taxFlag\": \"1\",\r\n        \"creditBla\": 18597,\r\n        \"totalAmt\": 20001,\r\n        \"apAmt\": 21001,\r\n        \"plusTax\": 1000,\r\n        \"taxRate\": 5,\r\n        \"totalGp\": 20001,\r\n        \"discountFlag\": \"1\",\r\n        \"lastAr\": 0,\r\n        \"sendFlag\": \"N\",\r\n        \"guarantAmt\": 0,\r\n        \"astsnId\": \"\",\r\n        \"warehouseId\": \"1\",\r\n        \"beginTime\": \"\",\r\n        \"endTime\": \"\",\r\n        \"updateFlag\": \"A\",\r\n        \"batchId\" : \"b9b03274f5804c7eaeb5b91326dc1b5f\"\r\n    },\r\n    \"field\": [],\r\n    \"jxcCsaqtn2List\": [\r\n        {\r\n            \"batchId\": \"\",\r\n            \"sortSeq\": 1,\r\n            \"productId\": 102,\r\n            \"productNumber\": 1,\r\n            \"saleProductPrice\": 20001,\r\n            \"salePrice\": 20001,\r\n            \"saleCost\": 0,\r\n            \"productDiscount\": 0,\r\n            \"productRemark\": \"\"\r\n        }\r\n    ],\r\n    \"examineFlowData\": {\r\n        \"label\": 17,\r\n        \"dataMap\": {\r\n            \"totalAmt\": 20001\r\n        },\r\n        \"optionalList\": []\r\n    }\r\n}",
											"options": {
												"raw": {
													"language": "json"
												}
											}
										},
										"url": {
											"raw": "{{URL}}/jxcCsaqtn1/addCsaqtn",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcCsaqtn1",
												"addCsaqtn"
											]
										}
									},
									"response": []
								},
								{
									"name": "報價單更新",
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "raw",
											"raw": "{\r\n  \"entity\": {\r\n    \"saqtn1No\": \"1BA1130019\",\r\n    \"saqtnTime\": \"2022-03-31\",\r\n    \"coCode\": \"1\",\r\n    \"deptCode\": \"A\",\r\n    \"customerId\": \"1260\",\r\n    \"customerType\": \"1\",\r\n    \"contactsId\": 267,\r\n    \"validTime\": \"2022-04-07\",\r\n    \"remark\": \"TEST REMARK\",\r\n    \"internalRemark\": \"\",\r\n    \"custPo\": \"\",\r\n    \"taxFlag\": \"\",\r\n    \"creditBla\": 0,\r\n    \"totalAmt\": 100,\r\n    \"apAmt\": 0,\r\n    \"plusTax\": 100,\r\n    \"taxRate\": 5,\r\n    \"totalGp\": 100,\r\n    \"discountFlag\": \"2\",\r\n    \"lastAr\": 100,\r\n    \"sendFlag\": \"\",\r\n    \"guarantAmt\": 100,\r\n    \"astsnId\": 119,\r\n    \"warehouseId\": \"1\",\r\n    \"beginTime\": \"\",\r\n    \"endTime\": \"\",\r\n    \"updateFlag\": \"A\",\r\n    \"saqtn1Id\": 19,\r\n    \"batchId\": \"58351005a7164f7b8d778cdd84cd3bf2\"\r\n  },\r\n  \"field\": [],\r\n  \"jxcCsaqtn2List\": [\r\n    {\r\n      \"batchId\": \"58351005a7164f7b8d778cdd84cd3bf2\",\r\n      \"sortSeq\": 1,\r\n      \"productId\": 101,\r\n      \"productNumber\": 1,\r\n      \"salePrice\": 0,\r\n      \"productDiscount\": 0,\r\n      \"productRemark\": \"\"\r\n    }\r\n  ]\r\n}",
											"options": {
												"raw": {
													"language": "json"
												}
											}
										},
										"url": {
											"raw": "{{URL}}/jxcCsaqtn1/addOrUpdate/:edit",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcCsaqtn1",
												"addOrUpdate",
												":edit"
											],
											"variable": [
												{
													"key": "edit",
													"value": "update"
												}
											]
										}
									},
									"response": []
								},
								{
									"name": "報價單刪除",
									"request": {
										"method": "POST",
										"header": [],
										"url": {
											"raw": "{{URL}}/jxcCsaqtn1/addOrUpadte/:edit",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcCsaqtn1",
												"addOrUpadte",
												":edit"
											],
											"variable": [
												{
													"key": "edit",
													"value": "update"
												}
											]
										}
									},
									"response": []
								},
								{
									"name": "報價單作廢",
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "formdata",
											"formdata": [
												{
													"key": "ids",
													"value": "61",
													"type": "text"
												}
											]
										},
										"url": {
											"raw": "{{URL}}/jxcCsaqtn1/setStateByIds",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcCsaqtn1",
												"setStateByIds"
											]
										}
									},
									"response": []
								},
								{
									"name": "查詢報價單關聯產品資訊",
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "formdata",
											"formdata": [
												{
													"key": "batchId",
													"value": "fd9d223f7d6b4f42978bb701f0f21900",
													"type": "text"
												}
											]
										},
										"url": {
											"raw": "{{URL}}/jxcCsaqtn2/queryJxcCsaqtn2List",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcCsaqtn2",
												"queryJxcCsaqtn2List"
											]
										}
									},
									"response": []
								},
								{
									"name": "銷售報價單PDF",
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "formdata",
											"formdata": [
												{
													"key": "id",
													"value": "22",
													"type": "text"
												}
											]
										},
										"url": {
											"raw": "{{URL}}/jxcCsaqtn1/exportPdf",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcCsaqtn1",
												"exportPdf"
											]
										}
									},
									"response": []
								}
							]
						},
						{
							"name": "銷售訂單",
							"item": [
								{
									"name": "查詢銷售訂單id",
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "formdata",
											"formdata": [
												{
													"key": "id",
													"value": "1",
													"type": "text"
												},
												{
													"key": "label",
													"value": "5",
													"type": "text"
												}
											]
										},
										"url": {
											"raw": "{{URL}}/jxcSale/queryById/:label",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcSale",
												"queryById",
												":label"
											],
											"variable": [
												{
													"key": "label",
													"value": "5"
												}
											]
										}
									},
									"response": []
								},
								{
									"name": "新增 銷售訂單",
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "raw",
											"raw": "{\r\n    \"entity\": {\r\n        \"orderNumber\": \"\",\r\n        \"orderTime\": \"2022-09-08\",\r\n        \"coCode\": \"1\",\r\n        \"deptCode\": \"A\",\r\n        \"customerId\": \"1308\",\r\n        \"uniformNo\": \"83530737\",\r\n        \"customerType\": \"N\",\r\n        \"saqtn1Id\": \"\",\r\n        \"issTime\": \"2022-09-08\",\r\n        \"invoTime\": \"2022-09-08\",\r\n        \"csadrId\": \"81410\",\r\n        \"vesselFlag\": \"A\",\r\n        \"shptabId\": \"60687\",\r\n        \"warehouseId\": \"1\",\r\n        \"custPo\": \"\",\r\n        \"remark\": \"禮拜一公休\",\r\n        \"recRmk\": \"\",\r\n        \"lastAr\": 0,\r\n        \"creditAmt\": 17868,\r\n        \"salePrice\": 2030,\r\n        \"plusTax\": 102,\r\n        \"taxRate\": 5,\r\n        \"apAmt\": 2132,\r\n        \"totalGp\": 2030,\r\n        \"taxFlag\": \"1\",\r\n        \"discountFlag\": \"1\",\r\n        \"paidType\": \"1\",\r\n        \"closeDd\": 25,\r\n        \"state\": 1\r\n    },\r\n    \"field\": [],\r\n    \"jxcSaleProductList\": [\r\n        {\r\n            \"batchId\": \"4a126bae226745738ca4e1e2c2a24133\",\r\n            \"productId\": 107,\r\n            \"productName\": \"原廠墨水 HP 3JA83AA #965XL 黃\",\r\n            \"saleProductNumber\": 1,\r\n            \"saleProductPrice\": 860,\r\n            \"saleProductSubtotal\": 860,\r\n            \"saleCost\": 0,\r\n            \"productRemark\": \"\",\r\n            \"discount\": 0,\r\n            \"customized\": null,\r\n            \"warehouseId\": 1\r\n        },\r\n        {\r\n            \"batchId\": \"1394c3e0eeb24812b28014dd0123e60e\",\r\n            \"productId\": 108,\r\n            \"productName\": \"原廠墨水 HP 3JA84AA #965XL 黑\",\r\n            \"saleProductNumber\": 1,\r\n            \"saleProductPrice\": 1170,\r\n            \"saleProductSubtotal\": 1170,\r\n            \"saleCost\": 0,\r\n            \"productRemark\": \"\",\r\n            \"discount\": 0,\r\n            \"customized\": null,\r\n            \"warehouseId\": \"5\"\r\n        }\r\n    ]\r\n}",
											"options": {
												"raw": {
													"language": "json"
												}
											}
										},
										"url": {
											"raw": "{{URL}}/jxcSale/addOrUpdate/:label",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcSale",
												"addOrUpdate",
												":label"
											],
											"variable": [
												{
													"key": "label",
													"value": "add"
												}
											]
										}
									},
									"response": []
								},
								{
									"name": "更新 銷售訂單",
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "raw",
											"raw": "{\r\n    \"entity\": {\r\n        \"orderNumber\": \"1CA11A0003\",\r\n        \"orderTime\": \"2022-10-03\",\r\n        \"coCode\": \"1\",\r\n        \"deptCode\": \"A\",\r\n        \"customerId\": \"1308\",\r\n        \"uniformNo\": \"83530737\",\r\n        \"customerType\": \"N\",\r\n        \"saqtn1Id\": \"\",\r\n        \"issTime\": \"2022-10-03\",\r\n        \"invoTime\": \"2022-10-03\",\r\n        \"csadrId\": \"81410\",\r\n        \"vesselFlag\": \"A\",\r\n        \"shptabId\": \"60687\",\r\n        \"warehouseId\": \"1\",\r\n        \"custPo\": \"\",\r\n        \"remark\": \"禮拜一公休\",\r\n        \"recRmk\": \"\",\r\n        \"lastAr\": 0,\r\n        \"creditAmt\": 17291,\r\n        \"salePrice\": 2580,\r\n        \"plusTax\": 129,\r\n        \"taxRate\": 5,\r\n        \"apAmt\": 2709,\r\n        \"totalGp\": 2580,\r\n        \"taxFlag\": \"1\",\r\n        \"discountFlag\": \"1\",\r\n        \"paidType\": \"1\",\r\n        \"closeDd\": 22,\r\n        \"saleId\": 63,\r\n        \"batchId\": \"503b6bb7f56341f78517d1958bfd8dd5\",\r\n        \"ownerUserId\": 14990,\r\n        \"state\": 1\r\n    },\r\n    \"field\": [],\r\n    \"jxcSaleProductList\": [\r\n        {\r\n            \"batchId\": \"1394c3e0eeb24812b28014dd0123e60e\",\r\n            \"productId\": 108,\r\n            \"productName\": \"原廠墨水 HP 3JA84AA #965XL 黑\",\r\n            \"saleProductId\": null,\r\n            \"saleProductNumber\": 2,\r\n            \"saleProductPrice\": 860,\r\n            \"saleProductSubtotal\": 1720,\r\n            \"saleCost\": 0,\r\n            \"productRemark\": \"\",\r\n            \"discount\": 0,\r\n            \"warehouseId\": 1\r\n        },\r\n        {\r\n            \"batchId\": \"72f66c58ba314400af1eb7d0e7abb8e4\",\r\n            \"productId\": 105,\r\n            \"productName\": \"原廠墨水 HP 3JA81AA #965XL 藍\",\r\n            \"saleProductNumber\": 1,\r\n            \"saleProductPrice\": 860,\r\n            \"saleProductSubtotal\": 860,\r\n            \"saleCost\": 0,\r\n            \"productRemark\": \"\",\r\n            \"discount\": 0,\r\n            \"customized\": null,\r\n            \"warehouseId\": \"1\"\r\n        }\r\n    ]\r\n}",
											"options": {
												"raw": {
													"language": "json"
												}
											}
										},
										"url": {
											"raw": "{{URL}}/jxcSale/addOrUpdate/:label",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcSale",
												"addOrUpdate",
												":label"
											],
											"variable": [
												{
													"key": "label",
													"value": "update"
												}
											]
										}
									},
									"response": []
								},
								{
									"name": "銷售訂製品 工作單",
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "formdata",
											"formdata": [
												{
													"key": "saleId",
													"value": "89",
													"type": "text"
												},
												{
													"key": "productId",
													"value": "115",
													"type": "text"
												}
											]
										},
										"url": {
											"raw": "{{URL}}/jxcSale/exportPdf",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcSale",
												"exportPdf"
											]
										}
									},
									"response": []
								},
								{
									"name": "銷售訂單產品接口",
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "formdata",
											"formdata": [
												{
													"key": "saleId",
													"value": "89",
													"type": "text"
												},
												{
													"key": "productId",
													"value": "115",
													"type": "text"
												}
											]
										},
										"url": {
											"raw": "{{URL}}/jxcSaleProduct/queryJxcSaleProductList?batchId=8b174da680fa4ebda506623e6d5d9615",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcSaleProduct",
												"queryJxcSaleProductList"
											],
											"query": [
												{
													"key": "batchId",
													"value": "8b174da680fa4ebda506623e6d5d9615"
												}
											]
										}
									},
									"response": []
								}
							]
						},
						{
							"name": "銷售出貨單",
							"item": [
								{
									"name": "新增 銷售出貨單",
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "raw",
											"raw": "{\r\n    \"entity\": {\r\n        \"issNo\": \"\",\r\n        \"issTime\": \"2022-09-23\",\r\n        \"saleId\": \"\",\r\n        \"saqtn1Id\": \"\",\r\n        \"coCode\": \"1\",\r\n        \"deptCode\": \"A\",\r\n        \"customerId\": \"956\",\r\n        \"uniformNo\": \"42695024\",\r\n        \"customerType\": \"N\",\r\n        \"csadrId\": \"81173\",\r\n        \"vesselFlag\": \"A\",\r\n        \"warehouseId\": \"1\",\r\n        \"custPo\": \"\",\r\n        \"remark\": \"\",\r\n        \"rnwchnFlag\": \"Y\",\r\n        \"taxFlag\": \"1\",\r\n        \"paidType\": \"1\",\r\n        \"closeDd\": 0,\r\n        \"noteDd\": 0,\r\n        \"deadLine\": \"\",\r\n        \"discountFlag\": \"1\",\r\n        \"totalDiscount\": 0,\r\n        \"lastAr\": 0,\r\n        \"creditAmt\": 20000,\r\n        \"invoNo\": \"\",\r\n        \"invoTime\": \"2022-09-23\",\r\n        \"arYyMm\": \"\",\r\n        \"totalGp\": 0,\r\n        \"salePrice\": 0,\r\n        \"plusTax\": 0,\r\n        \"apAmt\": 0,\r\n        \"arAmt\": 0\r\n    },\r\n    \"field\": [],\r\n    \"jxcIssProductList\": [\r\n        {\r\n            \"batchId\": \"\",\r\n            \"orderSeqNo\": 0,\r\n            \"productId\": 118,\r\n            \"productName\": \"影印紙 70P A4 中一刀(虛線) 2000張/箱\",\r\n            \"saleProductNumber\": 1,\r\n            \"saleProductPrice\": 0,\r\n            \"saleProductSubtotal\": 0,\r\n            \"saleCost\": 0,\r\n            \"productRemark\": \"\",\r\n            \"discount\": 0,\r\n            \"warehouseId\": \"1\"\r\n        }\r\n    ]\r\n}",
											"options": {
												"raw": {
													"language": "json"
												}
											}
										},
										"url": {
											"raw": "{{URL}}/jxcIss/addOrUpdate/:label",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcIss",
												"addOrUpdate",
												":label"
											],
											"variable": [
												{
													"key": "label",
													"value": "add"
												}
											]
										}
									},
									"response": []
								},
								{
									"name": "查巡銷售出貨單id",
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "formdata",
											"formdata": [
												{
													"key": "id",
													"value": "1",
													"type": "text"
												},
												{
													"key": "label",
													"value": "19",
													"type": "text"
												}
											]
										},
										"url": {
											"raw": "{{URL}}/jxcIss/queryById/:label",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcIss",
												"queryById",
												":label"
											],
											"variable": [
												{
													"key": "label",
													"value": "19"
												}
											]
										}
									},
									"response": []
								},
								{
									"name": "查詢銷售出貨單詳情",
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "formdata",
											"formdata": [
												{
													"key": "id",
													"value": "1",
													"type": "text"
												},
												{
													"key": "label",
													"value": "19",
													"type": "text"
												}
											]
										},
										"url": {
											"raw": "{{URL}}/jxcField/information/:label",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcField",
												"information",
												":label"
											],
											"variable": [
												{
													"key": "label",
													"value": "19"
												}
											]
										}
									},
									"response": []
								}
							]
						},
						{
							"name": "銷售退貨單",
							"item": [
								{
									"name": "查詢銷退單字段表頭",
									"request": {
										"method": "POST",
										"header": [],
										"url": {
											"raw": "{{URL}}/jxcField/queryListHead/:label",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcField",
												"queryListHead",
												":label"
											],
											"variable": [
												{
													"key": "label",
													"value": "6"
												}
											]
										}
									},
									"response": []
								},
								{
									"name": "查詢銷退單欄位",
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "formdata",
											"formdata": []
										},
										"url": {
											"raw": "{{URL}}/jxcField/queryField/:label",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcField",
												"queryField",
												":label"
											],
											"variable": [
												{
													"key": "label",
													"value": "6"
												}
											]
										}
									},
									"response": []
								},
								{
									"name": "查詢進銷存欄位",
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "formdata",
											"formdata": [
												{
													"key": "id",
													"value": "1",
													"type": "text"
												},
												{
													"key": "label",
													"value": "6",
													"type": "text"
												}
											]
										},
										"url": {
											"raw": "{{URL}}/jxcField/queryField/:label",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcField",
												"queryField",
												":label"
											],
											"variable": [
												{
													"key": "label",
													"value": "6"
												}
											]
										}
									},
									"response": []
								},
								{
									"name": "編輯頁面查詢銷售退貨單關聯產品",
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "formdata",
											"formdata": [
												{
													"key": "id",
													"value": "1",
													"type": "text",
													"disabled": true
												},
												{
													"key": "label",
													"value": "6",
													"type": "text"
												}
											]
										},
										"url": {
											"raw": "{{URL}}/jxcSalereturnProduct/queryEdSalereturnProductList?orderId=1&batchId=72189638176a467aae45a67c67d5288e",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcSalereturnProduct",
												"queryEdSalereturnProductList"
											],
											"query": [
												{
													"key": "orderId",
													"value": "1"
												},
												{
													"key": "batchId",
													"value": "72189638176a467aae45a67c67d5288e"
												}
											]
										}
									},
									"response": []
								}
							]
						},
						{
							"name": "取消採購",
							"item": [
								{
									"name": "修改採購轉單狀態",
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "formdata",
											"formdata": [
												{
													"key": "poTransFlag",
													"value": "3",
													"description": "表示從預設 2-系統轉單，設定成 3-業務轉單",
													"type": "text"
												},
												{
													"key": "ids",
													"value": "48",
													"description": "支援多筆id，逗號分隔，例如: '48,47,....'",
													"type": "text"
												}
											]
										},
										"url": {
											"raw": "{{URL}}/jxcSale/setPoTransFlag",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcSale",
												"setPoTransFlag"
											]
										}
									},
									"response": []
								}
							]
						}
					]
				},
				{
					"name": "庫存管理",
					"item": [
						{
							"name": "產品庫存",
							"item": [
								{
									"name": "(查詢) 產品庫存 欄位名稱",
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "raw",
											"raw": "{\r\n    \"searchCondition\" : \"618A2012\"\r\n}",
											"options": {
												"raw": {
													"language": "json"
												}
											}
										},
										"url": {
											"raw": "{{URL}}/jxcWarehouseProduct/queryHeadList",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcWarehouseProduct",
												"queryHeadList"
											]
										}
									},
									"response": []
								},
								{
									"name": "(查詢 + 條件) 產品庫存",
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "raw",
											"raw": "{\r\n    \"searchCondition\" : \"618A2012\"\r\n}",
											"options": {
												"raw": {
													"language": "json"
												}
											}
										},
										"url": {
											"raw": "{{URL}}/jxcWarehouseProduct/queryPageList",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcWarehouseProduct",
												"queryPageList"
											]
										}
									},
									"response": []
								},
								{
									"name": "倉庫產品庫存",
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "raw",
											"raw": "{\r\n    \"warehouseId\" : 1,\r\n    \"productId\" : 108,\r\n    \"coCode\" : \"1\",\r\n    \"label\" : 5\r\n}",
											"options": {
												"raw": {
													"language": "json"
												}
											}
										},
										"url": {
											"raw": "{{URL}}/jxcWarehouseProduct/queryStock",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcWarehouseProduct",
												"queryStock"
											]
										}
									},
									"response": []
								}
							]
						},
						{
							"name": "倉庫管理",
							"item": [
								{
									"name": "查詢分公司配送倉清單",
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "formdata",
											"formdata": [
												{
													"key": "deptCode",
													"value": "B",
													"type": "text"
												}
											]
										},
										"url": {
											"raw": "{{URL}}/jxcWarehouse/queryDeptCodeAllWarehouseList",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcWarehouse",
												"queryDeptCodeAllWarehouseList"
											]
										}
									},
									"response": []
								},
								{
									"name": "查詢倉庫 id",
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "formdata",
											"formdata": [
												{
													"key": "id",
													"value": "1",
													"type": "text"
												}
											]
										},
										"url": {
											"raw": "{{URL}}/jxcWarehouse/queryById",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcWarehouse",
												"queryById"
											]
										}
									},
									"response": []
								},
								{
									"name": "查詢倉庫代號",
									"request": {
										"method": "POST",
										"header": [],
										"body": {
											"mode": "formdata",
											"formdata": [
												{
													"key": "warehouseCode",
													"value": "A01",
													"type": "text"
												}
											]
										},
										"url": {
											"raw": "{{URL}}/jxcWarehouse/queryByWarehouseCode",
											"host": [
												"{{URL}}"
											],
											"path": [
												"jxcWarehouse",
												"queryByWarehouseCode"
											]
										}
									},
									"response": []
								}
							]
						}
					]
				}
			]
		},
		{
			"name": "審批流程",
			"item": [
				{
					"name": "查詢審批label條件欄位",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "formdata",
							"formdata": [
								{
									"key": "label",
									"value": "17",
									"type": "text"
								}
							]
						},
						"url": {
							"raw": "{{URL}}/jxcExamine/queryExamineField",
							"host": [
								"{{URL}}"
							],
							"path": [
								"jxcExamine",
								"queryExamineField"
							]
						}
					},
					"response": []
				}
			]
		}
	],
	"auth": {
		"type": "apikey"
	},
	"event": [
		{
			"listen": "prerequest",
			"script": {
				"type": "text/javascript",
				"exec": [
					"var URL = pm.variables.get(\"URL\");",
					"// var userInfoType = pm.variables.get(\"USERINDX\");",
					"var userName = pm.variables.get('USERNAME');",
					"var passWord = pm.variables.get('PASSWORD');",
					"",
					"const userInfo = [",
					"    {\"userName\": \"18810403021\", \"passWord\": \"123456a\", \"realName\": \"協理\" },",
					"    {\"userName\": \"18811003221\", \"passWord\": \"123456a\", \"realName\": \"耀震\" },",
					"    {\"userName\": \"18811003151\", \"passWord\": \"123456a\", \"realName\": \"嘉軒\" },",
					"    {\"userName\": \"18811006281\", \"passWord\": \"123456a\", \"realName\": \"威宏\" },",
					"    {\"userName\": \"18811003223\", \"passWord\": \"123456a\", \"realName\": \"業務(專員)\" },",
					"    {\"userName\": \"18811103088\", \"passWord\": \"123456a\", \"realName\": \"雲輝測試\" },",
					"    {\"userName\": \"18811003224\", \"passWord\": \"123456a\", \"realName\": \"William\" }",
					"]",
					"",
					"const config = {",
					"    url: URL + '/login',",
					"    method: 'POST',",
					"    header: 'Content-Type:application/json',",
					"    body: {",
					"        mode: \"raw\",",
					"        raw: JSON.stringify({",
					"            username: userName,",
					"            password: passWord",
					"            // username: userInfo[userInfoType].userName,",
					"            // password: userInfo[userInfoType].passWord,",
					"            // realname: userInfo[userInfoType].realName",
					"        })",
					"    }",
					"}   ",
					"",
					"pm.sendRequest(config, (err, res) => {",
					"    const token = res.json().data.adminToken",
					"    if (token) {",
					"        console.log(`Admin Token => ${token}`)        ",
					"        pm.request.headers.add({key: 'Admin-Token', value: token })",
					"    } else {",
					"        console.log('Can not get the Admin Token')",
					"    }",
					"})"
				]
			}
		},
		{
			"listen": "test",
			"script": {
				"type": "text/javascript",
				"exec": [
					""
				]
			}
		}
	],
	"variable": [
		{
			"key": "URL",
			"value": "localhost:8443"
		},
		{
			"key": "USERNAME",
			"value": "18811003221",
			"type": "string"
		},
		{
			"key": "PASSWORD",
			"value": "123456a",
			"type": "string"
		}
	]
}
```

</details>

# 常見四種POST提交數據方式

[application/x-www-form-urlencoded，multipart/form-data，application/json，text/xml](https://www.796t.com/content/1536302734.html)

# Config

<details>
<summary>登入資訊參數設定</summary>

![image](https://github.com/happy82527/MoreSkill/assets/8146645/8e6706c6-5436-4952-a813-554bb5668dd8)

</details>

<details>
<summary>Pre-request Script 用途說明</summary>

![image](https://github.com/happy82527/MoreSkill/assets/8146645/81d1f2f0-5d77-483e-99df-6690ee9883e8)
![image](https://github.com/happy82527/MoreSkill/assets/8146645/6bd35cd9-98e2-4f9c-a439-43f6a6a67f6e)

```
var URL = pm.variables.get("URL");

// var userInfoType = pm.variables.get("USERINDX");
var userName = pm.variables.get('USERNAME');
var passWord = pm.variables.get('PASSWORD');

const userInfo = [
    {"userName": "18810403021", "passWord": "123456a", "realName": "協理" },
    {"userName": "18811003221", "passWord": "123456a", "realName": "耀震" },
    {"userName": "18811003151", "passWord": "123456a", "realName": "嘉軒" },
    {"userName": "18811006281", "passWord": "123456a", "realName": "威宏" },
    {"userName": "18811003223", "passWord": "123456a", "realName": "業務(專員)" },
    {"userName": "18811103088", "passWord": "123456a", "realName": "雲輝測試" },
    {"userName": "18811003224", "passWord": "123456a", "realName": "William" }
]

const config = {
    url: URL + '/login',
    method: 'POST',
    header: 'Content-Type:application/json',
    body: {
        mode: "raw",
        raw: JSON.stringify({
            username: userName,
            password: passWord
            // username: userInfo[userInfoType].userName,
            // password: userInfo[userInfoType].passWord,
            // realname: userInfo[userInfoType].realName
        })
    }
}   

pm.sendRequest(config, (err, res) => {
    const token = res.json().data.adminToken
    if (token) {
        console.log(`Admin Token => ${token}`)        
        pm.request.headers.add({key: 'Admin-Token', value: token })
    } else {
        console.log('Can not get the Admin Token')
    }
})

```

</details>


<details>
<summary>pm全域變數</summary>

> Ref. [Postman JavaScript reference](https://learning.postman.com/docs/writing-scripts/script-references/postman-sandbox-api-reference/#using-variables-in-scripts#:\~:text=pm.variables)

- 'pm' object : mean "postman"

  ![image](https://github.com/happy82527/MoreSkill/assets/8146645/1be1a657-a629-4576-a759-d65399214258)

</details>

