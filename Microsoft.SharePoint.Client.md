# Microsoft.SharePoint.Client v16.1.0.0 API documentation

Created by [mddox](https://github.com/loxsmoke/mddox) on 2026-12-07

## All types

|   |   |   |
|---|---|---|
| [EntityInstanceIdEncoder Class](#entityinstanceidencoder-class) | [ExternalSubscriptionStore Class](#externalsubscriptionstore-class) | [AppBdcCatalog Class](#appbdccatalog-class) |
| [Entity Class](#entity-class) | [EntityField Class](#entityfield-class) | [EntityFieldPropertyNames Class](#entityfieldpropertynames-class) |
| [EntityIdentifier Class](#entityidentifier-class) | [EntityIdentifierPropertyNames Class](#entityidentifierpropertynames-class) | [EntityPropertyNames Class](#entitypropertynames-class) |
| [EntityView Class](#entityview-class) | [EntityViewObjectPropertyNames Class](#entityviewobjectpropertynames-class) | [EntityViewPropertyNames Class](#entityviewpropertynames-class) |
| [Filter Class](#filter-class) | [FilterPropertyNames Class](#filterpropertynames-class) | [LobSystemInstance Class](#lobsysteminstance-class) |
| [LobSystemInstancePropertyNames Class](#lobsysteminstancepropertynames-class) | [MethodExecutionResult Class](#methodexecutionresult-class) | [MethodExecutionResultObjectPropertyNames Class](#methodexecutionresultobjectpropertynames-class) |
| [ReturnParameterCollection Class](#returnparametercollection-class) | [TypeDescriptor Class](#typedescriptor-class) | [TypeDescriptorPropertyNames Class](#typedescriptorpropertynames-class) |
| [EntityFieldCollection Class](#entityfieldcollection-class) | [EntityIdentifierCollection Class](#entityidentifiercollection-class) | [EntityInstanceCollection Class](#entityinstancecollection-class) |
| [FilterCollection Class](#filtercollection-class) | [LobSystemInstanceCollection Class](#lobsysteminstancecollection-class) | [TypeDescriptorCollection Class](#typedescriptorcollection-class) |
| [EntityEventType Enum](#entityeventtype-enum) | [EntityFieldValueDictionary Class](#entityfieldvaluedictionary-class) | [EntityIdentity Class](#entityidentity-class) |
| [EntityIdentityPropertyNames Class](#entityidentitypropertynames-class) | [EntityInstance Class](#entityinstance-class) | [NotificationCallback Class](#notificationcallback-class) |
| [NotificationCallbackPropertyNames Class](#notificationcallbackpropertynames-class) | [Subscription Class](#subscription-class) | [SubscriptionPropertyNames Class](#subscriptionpropertynames-class) |
| [SPActivityResponseStatus Enum](#spactivityresponsestatus-enum) | [AtoScenario Enum](#atoscenario-enum) | [AppSource Enum](#appsource-enum) |
| [BrandingProfileType Enum](#brandingprofiletype-enum) | [CustomFontsResource Class](#customfontsresource-class) | [CustomFontsResourceType Enum](#customfontsresourcetype-enum) |
| [DesignPackageType Enum](#designpackagetype-enum) | [FileRequestBrandingAssetConfig Class](#filerequestbrandingassetconfig-class) | [FileRequestBrandingCdnInfo Class](#filerequestbrandingcdninfo-class) |
| [FileRequestBrandingProfile Class](#filerequestbrandingprofile-class) | [MnAApiCaller Enum](#mnaapicaller-enum) | [MnATapsStatusDetails Class](#mnatapsstatusdetails-class) |
| [OrgAssetFlags Enum](#orgassetflags-enum) | [OrgAssets Class](#orgassets-class) | [OrgAssetsLibrary Class](#orgassetslibrary-class) |
| [OrgAssetsLibraryCollection Class](#orgassetslibrarycollection-class) | [OrgAssetType Enum](#orgassettype-enum) | [SPEnterpriseContentTypeSyncTrigger Enum](#spenterprisecontenttypesynctrigger-enum) |
| [SPResilienceModeType Enum](#spresiliencemodetype-enum) | [TenantApplyFileVersionPolicyRequestAction Enum](#tenantapplyfileversionpolicyrequestaction-enum) | [UnlicensedOdbLicenseEnforcementWarningContext Class](#unlicensedodblicenseenforcementwarningcontext-class) |
| [UnlicensedOdbWarningStatus Enum](#unlicensedodbwarningstatus-enum) | [SemanticSearchCrawlerEnqueueItem Class](#semanticsearchcrawlerenqueueitem-class) | [SystemSiteLockExpirationResult Class](#systemsitelockexpirationresult-class) |
| [RestrictedSiteCreationMode Enum](#restrictedsitecreationmode-enum) | [RestrictedSiteCreationSiteType Enum](#restrictedsitecreationsitetype-enum) | [AttestationPolicyResourceStorage Class](#attestationpolicyresourcestorage-class) |
| [AuditData Class](#auditdata-class) | [AuditJobStatus Enum](#auditjobstatus-enum) | [AuditSearchRequestStatus Class](#auditsearchrequeststatus-class) |
| [AuthoritativeResourceProperties Class](#authoritativeresourceproperties-class) | [BulkInsertOperationResult Class](#bulkinsertoperationresult-class) | [ChangeHistoryReportType Enum](#changehistoryreporttype-enum) |
| [ContentEventActivityProcessedStatus Enum](#contenteventactivityprocessedstatus-enum) | [ContentEventCategory Enum](#contenteventcategory-enum) | [ContentManagementAssessmentOperationResult Class](#contentmanagementassessmentoperationresult-class) |
| [ContentManagementAssessmentPolicyReportDetails Class](#contentmanagementassessmentpolicyreportdetails-class) | [ContentManagementAssessmentResults Class](#contentmanagementassessmentresults-class) | [EventData Class](#eventdata-class) |
| [GovernanceHub Class](#governancehub-class) | [GroupSitesActivityDetail Class](#groupsitesactivitydetail-class) | [IHighVolumeComponent Interface](#ihighvolumecomponent-interface) |
| [ImpactedAsset Class](#impactedasset-class) | [InactiveSitePolicyResourceState Enum](#inactivesitepolicyresourcestate-enum) | [InactiveSitePolicyResourceStorage Class](#inactivesitepolicyresourcestorage-class) |
| [InactiveSitePolicyResourceStorageColumnName Enum](#inactivesitepolicyresourcestoragecolumnname-enum) | [InactiveSitePolicyResourceType Enum](#inactivesitepolicyresourcetype-enum) | [InsightsQueueItem Class](#insightsqueueitem-class) |
| [InsightsQueueItemStatus Enum](#insightsqueueitemstatus-enum) | [InsightsSummaryResponse Class](#insightssummaryresponse-class) | [ModifiedProperty Class](#modifiedproperty-class) |
| [OdbProvisioningStatus Enum](#odbprovisioningstatus-enum) | [OwnershipPolicyResourceStorage Class](#ownershippolicyresourcestorage-class) | [OwnershipPolicyResourceStorageColumnName Enum](#ownershippolicyresourcestoragecolumnname-enum) |
| [PageResponse Class](#pageresponse-class) | [Parameter Class](#parameter-class) | [PolicyAutomationTask Enum](#policyautomationtask-enum) |
| [PolicyDefinitionColumn Enum](#policydefinitioncolumn-enum) | [PolicyDefinitionState Enum](#policydefinitionstate-enum) | [PolicyExecutionStatus Enum](#policyexecutionstatus-enum) |
| [PolicyFrequencyUnits Enum](#policyfrequencyunits-enum) | [PolicyNotificationStatus Enum](#policynotificationstatus-enum) | [PolicyReportHeader Enum](#policyreportheader-enum) |
| [PolicyResourceState Enum](#policyresourcestate-enum) | [PolicyResourceStorage Class](#policyresourcestorage-class) | [PolicyResourceStorageColumnName Enum](#policyresourcestoragecolumnname-enum) |
| [PolicyResourceType Enum](#policyresourcetype-enum) | [PolicyTagValue Enum](#policytagvalue-enum) | [PolicyTemplate Enum](#policytemplate-enum) |
| [PolicyTypes Enum](#policytypes-enum) | [PolicyWorkItemType Enum](#policyworkitemtype-enum) | [RansomwareActivityColumn Enum](#ransomwareactivitycolumn-enum) |
| [RansomwareActivitySiteType Enum](#ransomwareactivitysitetype-enum) | [RansomwareActivityStatus Enum](#ransomwareactivitystatus-enum) | [RansomwareActivitySyncStatus Enum](#ransomwareactivitysyncstatus-enum) |
| [RansomwareClassification Enum](#ransomwareclassification-enum) | [RansomwareEventColumn Enum](#ransomwareeventcolumn-enum) | [RansomwareEventSiteRestorePointsColumn Enum](#ransomwareeventsiterestorepointscolumn-enum) |
| [RansomwareEventStatus Enum](#ransomwareeventstatus-enum) | [RansomwareInvestigationState Enum](#ransomwareinvestigationstate-enum) | [RansomwareProperties Class](#ransomwareproperties-class) |
| [RansomwareReportNameType Enum](#ransomwarereportnametype-enum) | [RansomwareSeverity Enum](#ransomwareseverity-enum) | [RansomwareSiteRestoreStatus Enum](#ransomwaresiterestorestatus-enum) |
| [RecentAdminActionReport Class](#recentadminactionreport-class) | [RecentAdminActionReportStatus Enum](#recentadminactionreportstatus-enum) | [RestrictedSearchStage Enum](#restrictedsearchstage-enum) |
| [ResultState Enum](#resultstate-enum) | [SharePointAdvancedManagementFeature Enum](#sharepointadvancedmanagementfeature-enum) | [SitePermissionsReportDetails Class](#sitepermissionsreportdetails-class) |
| [SPContentEventsCustomEmailProperty Class](#spcontenteventscustomemailproperty-class) | [TargetProperty Class](#targetproperty-class) | [TeamsSitesActivityDetail Class](#teamssitesactivitydetail-class) |
| [TenantAdminActionSource Enum](#tenantadminactionsource-enum) | [TenantAdminActionStatus Enum](#tenantadminactionstatus-enum) | [TenantAdminActionType Enum](#tenantadminactiontype-enum) |
| [TenantAdminListItemColumnValue Class](#tenantadminlistitemcolumnvalue-class) | [TenantAdminPolicyDefinition Class](#tenantadminpolicydefinition-class) | [TenantAdminPolicyReport Class](#tenantadminpolicyreport-class) |
| [TenantAdminRansomwareActivitiesOverview Class](#tenantadminransomwareactivitiesoverview-class) | [TenantAdminRansomwareActivity Class](#tenantadminransomwareactivity-class) | [TenantAdminRansomwareEvent Class](#tenantadminransomwareevent-class) |
| [TenantAdminRansomwareEventSiteRestorePoint Class](#tenantadminransomwareeventsiterestorepoint-class) | [TenantAdminRansomwareEventsOverview Class](#tenantadminransomwareeventsoverview-class) | [TenantAdminRecentAction Class](#tenantadminrecentaction-class) |
| [TenantAdminRecentActionPayload Class](#tenantadminrecentactionpayload-class) | [TenantSettingsActionType Enum](#tenantsettingsactiontype-enum) | [UnifiedAuditRecord Class](#unifiedauditrecord-class) |
| [CatalogManagementCategory Class](#catalogmanagementcategory-class) | [CatalogManagementCategorySource Enum](#catalogmanagementcategorysource-enum) | [CatalogManagementCustomPropertyMap Class](#catalogmanagementcustompropertymap-class) |
| [CatalogManagementGroup Class](#catalogmanagementgroup-class) | [CatalogManagementSchema Class](#catalogmanagementschema-class) | [CatalogManagementSettings Class](#catalogmanagementsettings-class) |
| [CatalogManagementStatus Class](#catalogmanagementstatus-class) | [CustomSitePropertyData Class](#customsitepropertydata-class) | [ExtendedAttributeSettings Class](#extendedattributesettings-class) |
| [ExtendedPropertyMap Class](#extendedpropertymap-class) | [ExtendedPropertyType Enum](#extendedpropertytype-enum) | [Property Class](#property-class) |
| [PropertyValue Class](#propertyvalue-class) | [RcdCategoriesMap Class](#rcdcategoriesmap-class) | [RcdCategoryDetailResult Class](#rcdcategorydetailresult-class) |
| [RcdGroupDefinition Class](#rcdgroupdefinition-class) | [RcdGroupMetadata Class](#rcdgroupmetadata-class) | [RcdGroupStatus Enum](#rcdgroupstatus-enum) |
| [RcdOperationStatus Enum](#rcdoperationstatus-enum) | [RcdOperationType Enum](#rcdoperationtype-enum) | [RcdSaveResult Class](#rcdsaveresult-class) |
| [RcdSiteStatusDetail Class](#rcdsitestatusdetail-class) | [SiteOwnerData Class](#siteownerdata-class) | [SitePropertyScopeConfig Class](#sitepropertyscopeconfig-class) |
| [SiteScopeOption Enum](#sitescopeoption-enum) | [UploadedSiteCategory Class](#uploadedsitecategory-class) | [UploadedSiteCategoryMetadata Class](#uploadedsitecategorymetadata-class) |
| [UploadedSiteGroupDefinition Class](#uploadedsitegroupdefinition-class) | [UploadedSiteGroupMetadata Class](#uploadedsitegroupmetadata-class) | [ValueDisplayNameSettings Class](#valuedisplaynamesettings-class) |
| [AdaptiveCardConfig Class](#adaptivecardconfig-class) | [BaseMetadata Class](#basemetadata-class) | [BaseRawDataSources Class](#baserawdatasources-class) |
| [CopilotTranspilerPayload Class](#copilottranspilerpayload-class) | [CopilotTranspilerResponse Class](#copilottranspilerresponse-class) | [ReportDetails Class](#reportdetails-class) |
| [ReportMetadata Class](#reportmetadata-class) | [ReportRow Class](#reportrow-class) | [TranspilerResponse Class](#transpilerresponse-class) |
| [TranspilerStatement Class](#transpilerstatement-class) | [ReportInsightsFeatureType Enum](#reportinsightsfeaturetype-enum) | [DatasetMetadataInfo Class](#datasetmetadatainfo-class) |
| [DatasetMetadataRequestInfo Class](#datasetmetadatarequestinfo-class) | [DatasetMetadataResponse Class](#datasetmetadataresponse-class) | [DatasetPolicyMetadataInfo Class](#datasetpolicymetadatainfo-class) |
| [DatasetType Enum](#datasettype-enum) | [FilteredReportExportMetadata Class](#filteredreportexportmetadata-class) | [ReportQueryResponse Class](#reportqueryresponse-class) |
| [ReportTimeWindow Enum](#reporttimewindow-enum) | [AgreementsSolutionBillingOperation Enum](#agreementssolutionbillingoperation-enum) | [ApprovalsController Class](#approvalscontroller-class) |
| [ApproveItemApprovalRequestPayload Class](#approveitemapprovalrequestpayload-class) | [CancelItemApprovalRequestPayload Class](#cancelitemapprovalrequestpayload-class) | [CreateItemApprovalRequestPayload Class](#createitemapprovalrequestpayload-class) |
| [FieldCreationParameters Class](#fieldcreationparameters-class) | [FieldInsertionItem Class](#fieldinsertionitem-class) | [FieldInsertionPayload Class](#fieldinsertionpayload-class) |
| [FieldItemInsertionDetails Class](#fielditeminsertiondetails-class) | [RejectItemApprovalRequestPayload Class](#rejectitemapprovalrequestpayload-class) | [TemplateCreationParameters Class](#templatecreationparameters-class) |
| [ClientPeoplePickerQueryParameters Class](#clientpeoplepickerqueryparameters-class) | [ClientPeoplePickerWebServiceInterface Class](#clientpeoplepickerwebserviceinterface-class) | [PeoplePickerQuerySettings Class](#peoplepickerquerysettings-class) |
| [PickerEntityInformation Class](#pickerentityinformation-class) | [PickerEntityInformationPropertyNames Class](#pickerentityinformationpropertynames-class) | [PickerEntityInformationRequest Class](#pickerentityinformationrequest-class) |
| [SPACSServicePrincipalInfo Class](#spacsserviceprincipalinfo-class) | [BaselineSecurityModeThirdPartyAppHPASetting Class](#baselinesecuritymodethirdpartyapphpasetting-class) | [JITDlpExecutionMode Enum](#jitdlpexecutionmode-enum) |
| [SPJitDlpPolicyData Class](#spjitdlppolicydata-class) | [OrgAssetsLibraryConfigParam Class](#orgassetslibraryconfigparam-class) | [BusinessAppMigrationOperationStatus Enum](#businessappmigrationoperationstatus-enum) |
| [AccessRequests Class](#accessrequests-class) | [AddFieldOptions Enum](#addfieldoptions-enum) | [AdditionalAccessStatus Enum](#additionalaccessstatus-enum) |
| [AdditionalAccessStatusResponseCode Enum](#additionalaccessstatusresponsecode-enum) | [AgreementController Class](#agreementcontroller-class) | [AgreementCountryResponse Class](#agreementcountryresponse-class) |
| [AgreementDataPair Class](#agreementdatapair-class) | [AgreementDocument Class](#agreementdocument-class) | [AgreementDocumentsInfo Class](#agreementdocumentsinfo-class) |
| [AgreementImportData Class](#agreementimportdata-class) | [AgreementLocation Class](#agreementlocation-class) | [AgreementLocationData Class](#agreementlocationdata-class) |
| [AgreementMetaData Class](#agreementmetadata-class) | [AgreementPermissionsController Class](#agreementpermissionscontroller-class) | [AgreementPermissionsData Class](#agreementpermissionsdata-class) |
| [AgreementReportBaseData Class](#agreementreportbasedata-class) | [AgreementReportFilter Class](#agreementreportfilter-class) | [AgreementReportsController Class](#agreementreportscontroller-class) |
| [AgreementSearchParameters Class](#agreementsearchparameters-class) | [AgreementsSolutionEnabledSitesResponse Class](#agreementssolutionenabledsitesresponse-class) | [AgreementsSolutionFileContext Class](#agreementssolutionfilecontext-class) |
| [AgreementSummaryData Class](#agreementsummarydata-class) | [AgreementWorkFlowResponse Class](#agreementworkflowresponse-class) | [Alert Class](#alert-class) |
| [AlertCollection Class](#alertcollection-class) | [AlertCreationInformation Class](#alertcreationinformation-class) | [AlertDeliveryChannel Enum](#alertdeliverychannel-enum) |
| [AlertEventType Enum](#alerteventtype-enum) | [AlertFrequency Enum](#alertfrequency-enum) | [AlertObjectPropertyNames Class](#alertobjectpropertynames-class) |
| [AlertPropertyNames Class](#alertpropertynames-class) | [AlertStatus Enum](#alertstatus-enum) | [AlertType Enum](#alerttype-enum) |
| [AlternateUrl Class](#alternateurl-class) | [AlternateUrlPropertyNames Class](#alternateurlpropertynames-class) | [AnonymousLinkType Enum](#anonymouslinktype-enum) |
| [App Class](#app-class) | [AppCatalog Class](#appcatalog-class) | [AppConfiguration Class](#appconfiguration-class) |
| [AppConfigurationPropertyNames Class](#appconfigurationpropertynames-class) | [AppInstance Class](#appinstance-class) | [AppInstanceErrorDetails Class](#appinstanceerrordetails-class) |
| [AppInstanceErrorDetailsPropertyNames Class](#appinstanceerrordetailspropertynames-class) | [AppInstanceErrorSource Enum](#appinstanceerrorsource-enum) | [AppInstanceErrorType Enum](#appinstanceerrortype-enum) |
| [AppInstancePropertyNames Class](#appinstancepropertynames-class) | [AppInstanceStatus Enum](#appinstancestatus-enum) | [AppLicense Class](#applicense-class) |
| [AppLicenseCollection Class](#applicensecollection-class) | [AppLicenseType Enum](#applicensetype-enum) | [AppPrincipal Class](#appprincipal-class) |
| [AppPrincipalConfiguration Class](#appprincipalconfiguration-class) | [AppPrincipalCredential Class](#appprincipalcredential-class) | [AppPrincipalCredentialReference Class](#appprincipalcredentialreference-class) |
| [AppPrincipalIdentityProvider Class](#appprincipalidentityprovider-class) | [AppPrincipalManager Class](#appprincipalmanager-class) | [AppPrincipalName Class](#appprincipalname-class) |
| [AppPrincipalPropertyNames Class](#appprincipalpropertynames-class) | [AppProperties Class](#appproperties-class) | [AppPropertyNames Class](#apppropertynames-class) |
| [ApprovalRequest Class](#approvalrequest-class) | [ApprovalRequestPropertyNames Class](#approvalrequestpropertynames-class) | [Approvals Class](#approvals-class) |
| [ApprovalsCreateRequestParameters Class](#approvalscreaterequestparameters-class) | [ApprovalsManager Class](#approvalsmanager-class) | [ApprovalsProperties Class](#approvalsproperties-class) |
| [ApproverSource Enum](#approversource-enum) | [AppSettingsInTeams Class](#appsettingsinteams-class) | [AppSiteContext Class](#appsitecontext-class) |
| [AppSiteContextUtility Class](#appsitecontextutility-class) | [AppStatus Enum](#appstatus-enum) | [AppTile Class](#apptile-class) |
| [AppTileCollection Class](#apptilecollection-class) | [AppTileProperties Class](#apptileproperties-class) | [AppTilePropertyNames Class](#apptilepropertynames-class) |
| [AppType Enum](#apptype-enum) | [AppViewCreationInfo Class](#appviewcreationinfo-class) | [ArchiveStatus Enum](#archivestatus-enum) |
| [AsyncReadJobInfo Class](#asyncreadjobinfo-class) | [AsyncReadOptions Class](#asyncreadoptions-class) | [Attachment Class](#attachment-class) |
| [AttachmentCollection Class](#attachmentcollection-class) | [AttachmentCreationInformation Class](#attachmentcreationinformation-class) | [AttachmentPropertyNames Class](#attachmentpropertynames-class) |
| [Audience Class](#audience-class) | [Audit Class](#audit-class) | [AuditMaskType Enum](#auditmasktype-enum) |
| [AuditPropertyNames Class](#auditpropertynames-class) | [AutoLabellingWorkInformation Class](#autolabellingworkinformation-class) | [BasePermissions Class](#basepermissions-class) |
| [BaseRequestParams Class](#baserequestparams-class) | [BaseType Enum](#basetype-enum) | [BrandCenter Class](#brandcenter-class) |
| [BrandCenterConfiguration Class](#brandcenterconfiguration-class) | [BrandFontFileDeleteResult Class](#brandfontfiledeleteresult-class) | [Broker Class](#broker-class) |
| [BrowserFileHandling Enum](#browserfilehandling-enum) | [BUSettingsConfigurationController Class](#busettingsconfigurationcontroller-class) | [CAAEFieldElement Class](#caaefieldelement-class) |
| [CAAESnippetElement Class](#caaesnippetelement-class) | [CAFieldValue Class](#cafieldvalue-class) | [CalendarType Enum](#calendartype-enum) |
| [CamlQuery Class](#camlquery-class) | [CampaignCommunicationEntity Class](#campaigncommunicationentity-class) | [CampaignEntity Class](#campaignentity-class) |
| [CampaignSummary Class](#campaignsummary-class) | [CampaignUserInfo Class](#campaignuserinfo-class) | [Change Class](#change-class) |
| [ChangeAlert Class](#changealert-class) | [ChangeAlertPropertyNames Class](#changealertpropertynames-class) | [ChangeAppConsentPrincipal Class](#changeappconsentprincipal-class) |
| [ChangeAppConsentPrincipalPropertyNames Class](#changeappconsentprincipalpropertynames-class) | [ChangeCollection Class](#changecollection-class) | [ChangeCollectionPropertyNames Class](#changecollectionpropertynames-class) |
| [ChangeContentType Class](#changecontenttype-class) | [ChangeContentTypePropertyNames Class](#changecontenttypepropertynames-class) | [ChangeField Class](#changefield-class) |
| [ChangeFieldPropertyNames Class](#changefieldpropertynames-class) | [ChangeFile Class](#changefile-class) | [ChangeFilePropertyNames Class](#changefilepropertynames-class) |
| [ChangeFolder Class](#changefolder-class) | [ChangeFolderPropertyNames Class](#changefolderpropertynames-class) | [ChangeGroup Class](#changegroup-class) |
| [ChangeGroupPropertyNames Class](#changegrouppropertynames-class) | [ChangeItem Class](#changeitem-class) | [ChangeItemPropertyNames Class](#changeitempropertynames-class) |
| [ChangeList Class](#changelist-class) | [ChangeListObjectPropertyNames Class](#changelistobjectpropertynames-class) | [ChangeListPropertyNames Class](#changelistpropertynames-class) |
| [ChangeLogItemQuery Class](#changelogitemquery-class) | [ChangePropertyNames Class](#changepropertynames-class) | [ChangeQuery Class](#changequery-class) |
| [ChangeSite Class](#changesite-class) | [ChangeToken Class](#changetoken-class) | [ChangeType Enum](#changetype-enum) |
| [ChangeUser Class](#changeuser-class) | [ChangeUserPropertyNames Class](#changeuserpropertynames-class) | [ChangeView Class](#changeview-class) |
| [ChangeViewPropertyNames Class](#changeviewpropertynames-class) | [ChangeWeb Class](#changeweb-class) | [ChangeWebPropertyNames Class](#changewebpropertynames-class) |
| [ChannelCapabilities Class](#channelcapabilities-class) | [CheckedOutFile Class](#checkedoutfile-class) | [CheckedOutFileCollection Class](#checkedoutfilecollection-class) |
| [CheckedOutFileObjectPropertyNames Class](#checkedoutfileobjectpropertynames-class) | [CheckedOutFilePropertyNames Class](#checkedoutfilepropertynames-class) | [CheckinType Enum](#checkintype-enum) |
| [CheckOutType Enum](#checkouttype-enum) | [ChoiceFormatType Enum](#choiceformattype-enum) | [ClassificationResult Class](#classificationresult-class) |
| [ClientContext Class](#clientcontext-class) | [CoAuthConfiguration Class](#coauthconfiguration-class) | [CoAuthConnectivityUpdateReason Enum](#coauthconnectivityupdatereason-enum) |
| [ColumnTypeInfo Class](#columntypeinfo-class) | [CompatibilityRange Class](#compatibilityrange-class) | [ConfigurationData Class](#configurationdata-class) |
| [ConfiguredUserInfo Class](#configureduserinfo-class) | [ContentAssemblyFileInfo Class](#contentassemblyfileinfo-class) | [ContentAssemblyFormAnswer Class](#contentassemblyformanswer-class) |
| [ContentAssemblyModernTemplateColumnsMappingInfo Class](#contentassemblymoderntemplatecolumnsmappinginfo-class) | [ContentControlInfo Class](#contentcontrolinfo-class) | [ContentSolution Class](#contentsolution-class) |
| [ContentSolutionObjectPropertyNames Class](#contentsolutionobjectpropertynames-class) | [ContentType Class](#contenttype-class) | [ContentTypeCollection Class](#contenttypecollection-class) |
| [ContentTypeCreationInformation Class](#contenttypecreationinformation-class) | [ContentTypeId Class](#contenttypeid-class) | [ContentTypeObjectPropertyNames Class](#contenttypeobjectpropertynames-class) |
| [ContentTypePropertyNames Class](#contenttypepropertynames-class) | [CopyJobProgress Class](#copyjobprogress-class) | [CopyMigrationInfo Class](#copymigrationinfo-class) |
| [CopyMigrationOptions Class](#copymigrationoptions-class) | [CopySourceInfo Class](#copysourceinfo-class) | [CountByDate Class](#countbydate-class) |
| [CreatableItemInfo Class](#creatableiteminfo-class) | [CreatableItemInfoCollection Class](#creatableiteminfocollection-class) | [CreatablesInfo Class](#creatablesinfo-class) |
| [CreatablesInfoPropertyNames Class](#creatablesinfopropertynames-class) | [CreateAgreementFolderInfo Class](#createagreementfolderinfo-class) | [CreateHVCSItemApprovalRequestParameters Class](#createhvcsitemapprovalrequestparameters-class) |
| [CreateTemplateResponse Class](#createtemplateresponse-class) | [CurrencyInformation Class](#currencyinformation-class) | [CurrencyInformationCollection Class](#currencyinformationcollection-class) |
| [CurrencyList Class](#currencylist-class) | [CustomActionElement Class](#customactionelement-class) | [CustomActionElementCollection Class](#customactionelementcollection-class) |
| [CustomerKeyInfo Class](#customerkeyinfo-class) | [CustomerKeyStatus Enum](#customerkeystatus-enum) | [CustomerKeyStatusInfo Class](#customerkeystatusinfo-class) |
| [CustomerKeyVaultInfo Class](#customerkeyvaultinfo-class) | [CustomerKeyVaultKeyType Enum](#customerkeyvaultkeytype-enum) | [CustomerRecoveryKeyMode Enum](#customerrecoverykeymode-enum) |
| [CustomizedFormsPage Class](#customizedformspage-class) | [CustomizedFormsPageCollection Class](#customizedformspagecollection-class) | [CustomizedPageStatus Enum](#customizedpagestatus-enum) |
| [DashboardItem Class](#dashboarditem-class) | [DashboardItemInfo Class](#dashboarditeminfo-class) | [DateTimeFieldFormatType Enum](#datetimefieldformattype-enum) |
| [DateTimeFieldFriendlyFormatType Enum](#datetimefieldfriendlyformattype-enum) | [DesktopSettings Class](#desktopsettings-class) | [DestinationLibraryInfo Class](#destinationlibraryinfo-class) |
| [DeviationAnalysisRule Class](#deviationanalysisrule-class) | [DeviationAnalysisRulesController Class](#deviationanalysisrulescontroller-class) | [DlpPolicyTip Class](#dlppolicytip-class) |
| [DlpPolicyTipPropertyNames Class](#dlppolicytippropertynames-class) | [DocumentGenerationInfo Class](#documentgenerationinfo-class) | [DocumentLibraryInformation Class](#documentlibraryinformation-class) |
| [DocumentLocation Class](#documentlocation-class) | [DocumentTemplateType Enum](#documenttemplatetype-enum) | [DraftVisibilityType Enum](#draftvisibilitytype-enum) |
| [EffectiveBasePermissions Class](#effectivebasepermissions-class) | [EffectiveInformationRightsManagementSettings Class](#effectiveinformationrightsmanagementsettings-class) | [EffectiveInformationRightsManagementSettingsPropertyNames Class](#effectiveinformationrightsmanagementsettingspropertynames-class) |
| [EmployeeEngagement Class](#employeeengagement-class) | [EncryptionOption Class](#encryptionoption-class) | [EnqueueJobInformation Class](#enqueuejobinformation-class) |
| [EnqueueJobStatus Enum](#enqueuejobstatus-enum) | [eSign Class](#esign-class) | [eSignInternal Class](#esigninternal-class) |
| [eSignSelectedWriteBackInternal Class](#esignselectedwritebackinternal-class) | [EventReceiverDefinition Class](#eventreceiverdefinition-class) | [EventReceiverDefinitionCollection Class](#eventreceiverdefinitioncollection-class) |
| [EventReceiverDefinitionCreationInformation Class](#eventreceiverdefinitioncreationinformation-class) | [EventReceiverDefinitionPropertyNames Class](#eventreceiverdefinitionpropertynames-class) | [EventReceiverSynchronization Enum](#eventreceiversynchronization-enum) |
| [EventReceiverType Enum](#eventreceivertype-enum) | [ExceptionDetails Class](#exceptiondetails-class) | [ExternalAppPrincipalCreationParameters Class](#externalappprincipalcreationparameters-class) |
| [FavoritedItemsParams Class](#favoriteditemsparams-class) | [FavoriteItemCollection Class](#favoriteitemcollection-class) | [FavoriteListHomeItem Class](#favoritelisthomeitem-class) |
| [FavoriteLists Class](#favoritelists-class) | [FavoriteListsSubstrate Class](#favoritelistssubstrate-class) | [Feature Class](#feature-class) |
| [FeatureCollection Class](#featurecollection-class) | [FeatureDefinitionScope Enum](#featuredefinitionscope-enum) | [FeaturePropertyNames Class](#featurepropertynames-class) |
| [Field Class](#field-class) | [FieldCalculated Class](#fieldcalculated-class) | [FieldCalculatedErrorValue Class](#fieldcalculatederrorvalue-class) |
| [FieldCalculatedPropertyNames Class](#fieldcalculatedpropertynames-class) | [FieldChoice Class](#fieldchoice-class) | [FieldChoicePropertyNames Class](#fieldchoicepropertynames-class) |
| [FieldCollection Class](#fieldcollection-class) | [FieldCollectionPropertyNames Class](#fieldcollectionpropertynames-class) | [FieldComputed Class](#fieldcomputed-class) |
| [FieldComputedPropertyNames Class](#fieldcomputedpropertynames-class) | [FieldCurrency Class](#fieldcurrency-class) | [FieldCurrencyPropertyNames Class](#fieldcurrencypropertynames-class) |
| [FieldDateTime Class](#fielddatetime-class) | [FieldDateTimePropertyNames Class](#fielddatetimepropertynames-class) | [FieldGeolocation Class](#fieldgeolocation-class) |
| [FieldGeolocationValue Class](#fieldgeolocationvalue-class) | [FieldGuid Class](#fieldguid-class) | [FieldIndexStatus Enum](#fieldindexstatus-enum) |
| [FieldLink Class](#fieldlink-class) | [FieldLinkCollection Class](#fieldlinkcollection-class) | [FieldLinkCreationInformation Class](#fieldlinkcreationinformation-class) |
| [FieldLinkPropertyNames Class](#fieldlinkpropertynames-class) | [FieldLocation Class](#fieldlocation-class) | [FieldLookup Class](#fieldlookup-class) |
| [FieldLookupPropertyNames Class](#fieldlookuppropertynames-class) | [FieldLookupValue Class](#fieldlookupvalue-class) | [FieldMultiChoice Class](#fieldmultichoice-class) |
| [FieldMultiChoicePropertyNames Class](#fieldmultichoicepropertynames-class) | [FieldMultiLineText Class](#fieldmultilinetext-class) | [FieldMultiLineTextPropertyNames Class](#fieldmultilinetextpropertynames-class) |
| [FieldNumber Class](#fieldnumber-class) | [FieldNumberPropertyNames Class](#fieldnumberpropertynames-class) | [FieldObjectPropertyNames Class](#fieldobjectpropertynames-class) |
| [FieldPropertyNames Class](#fieldpropertynames-class) | [FieldRatingScale Class](#fieldratingscale-class) | [FieldRatingScalePropertyNames Class](#fieldratingscalepropertynames-class) |
| [FieldRatingScaleQuestionAnswer Class](#fieldratingscalequestionanswer-class) | [FieldStringValues Class](#fieldstringvalues-class) | [FieldText Class](#fieldtext-class) |
| [FieldTextPropertyNames Class](#fieldtextpropertynames-class) | [FieldThumbnail Class](#fieldthumbnail-class) | [FieldType Enum](#fieldtype-enum) |
| [FieldUrl Class](#fieldurl-class) | [FieldUrlPropertyNames Class](#fieldurlpropertynames-class) | [FieldUrlValue Class](#fieldurlvalue-class) |
| [FieldUser Class](#fielduser-class) | [FieldUserPropertyNames Class](#fielduserpropertynames-class) | [FieldUserSelectionMode Enum](#fielduserselectionmode-enum) |
| [FieldUserValue Class](#fielduservalue-class) | [FieldValuesWithUrl Class](#fieldvalueswithurl-class) | [File Class](#file-class) |
| [FileArchiveStatus Enum](#filearchivestatus-enum) | [FileCollection Class](#filecollection-class) | [FileCollectionAddParameters Class](#filecollectionaddparameters-class) |
| [FileCreationInformation Class](#filecreationinformation-class) | [FileDeleteParameters Class](#filedeleteparameters-class) | [FileLevel Enum](#filelevel-enum) |
| [FileObjectPropertyNames Class](#fileobjectpropertynames-class) | [FilePropertyNames Class](#filepropertynames-class) | [FileSaveBinaryInformation Class](#filesavebinaryinformation-class) |
| [FileSystemObjectType Enum](#filesystemobjecttype-enum) | [FileVersion Class](#fileversion-class) | [FileVersionBatchDeleteMode Enum](#fileversionbatchdeletemode-enum) |
| [FileVersionBatchDeleteParameters Class](#fileversionbatchdeleteparameters-class) | [FileVersionCollection Class](#fileversioncollection-class) | [FileVersionEvent Class](#fileversionevent-class) |
| [FileVersionEventCollection Class](#fileversioneventcollection-class) | [FileVersionEventPropertyNames Class](#fileversioneventpropertynames-class) | [FileVersionEventType Enum](#fileversioneventtype-enum) |
| [FileVersionObjectPropertyNames Class](#fileversionobjectpropertynames-class) | [FileVersionPropertyNames Class](#fileversionpropertynames-class) | [FlowSynchronizationResult Class](#flowsynchronizationresult-class) |
| [FlowSynchronizationResultPropertyNames Class](#flowsynchronizationresultpropertynames-class) | [FlowSynchronizationStatus Enum](#flowsynchronizationstatus-enum) | [Folder Class](#folder-class) |
| [FolderCollection Class](#foldercollection-class) | [FolderCollectionAddParameters Class](#foldercollectionaddparameters-class) | [FolderColoringInformation Class](#foldercoloringinformation-class) |
| [FolderDeleteParameters Class](#folderdeleteparameters-class) | [FolderObjectPropertyNames Class](#folderobjectpropertynames-class) | [FolderPropertyNames Class](#folderpropertynames-class) |
| [FollowedSitesParams Class](#followedsitesparams-class) | [FontOption Class](#fontoption-class) | [FontPackageCreationParameters Class](#fontpackagecreationparameters-class) |
| [FontPackageStore Enum](#fontpackagestore-enum) | [FooterAlignment Enum](#footeralignment-enum) | [FooterLayoutType Enum](#footerlayouttype-enum) |
| [FooterVariantThemeType Enum](#footervariantthemetype-enum) | [Form Class](#form-class) | [FormCollection Class](#formcollection-class) |
| [FormDigestInfo Class](#formdigestinfo-class) | [FormPropertyNames Class](#formpropertynames-class) | [GetListItemVersionsParameters Class](#getlistitemversionsparameters-class) |
| [GetListsParameters Class](#getlistsparameters-class) | [GetNextAgreementWorkFlowRequest Class](#getnextagreementworkflowrequest-class) | [GridInitInfoType Class](#gridinitinfotype-class) |
| [Group Class](#group-class) | [GroupCollection Class](#groupcollection-class) | [GroupCreationInformation Class](#groupcreationinformation-class) |
| [GroupObjectPropertyNames Class](#groupobjectpropertynames-class) | [GroupPropertyNames Class](#grouppropertynames-class) | [Hashtag Class](#hashtag-class) |
| [HeaderLayoutType Enum](#headerlayouttype-enum) | [HomeSiteNavConfiguration Class](#homesitenavconfiguration-class) | [HomeSiteReference Class](#homesitereference-class) |
| [HomeSitesDetails Class](#homesitesdetails-class) | [HTMLFieldSecuritySetting Class](#htmlfieldsecuritysetting-class) | [HubSiteCreationInformation Class](#hubsitecreationinformation-class) |
| [InformationRightsManagementFileSettings Class](#informationrightsmanagementfilesettings-class) | [InformationRightsManagementFileSettingsPropertyNames Class](#informationrightsmanagementfilesettingspropertynames-class) | [InformationRightsManagementSettings Class](#informationrightsmanagementsettings-class) |
| [InformationRightsManagementSettingsPropertyNames Class](#informationrightsmanagementsettingspropertynames-class) | [IngestionTaskKey Class](#ingestiontaskkey-class) | [InsertFieldResponse Class](#insertfieldresponse-class) |
| [ItemOrderUpdateValue Class](#itemorderupdatevalue-class) | [KnowledgeHub Class](#knowledgehub-class) | [KnowledgeHubSiteReference Class](#knowledgehubsitereference-class) |
| [KnowledgeSite Class](#knowledgesite-class) | [LabelAccessControlData Class](#labelaccesscontroldata-class) | [Language Class](#language-class) |
| [LanguageCollection Class](#languagecollection-class) | [LibraryDetails Class](#librarydetails-class) | [List Class](#list-class) |
| [ListBloomFilter Class](#listbloomfilter-class) | [ListBloomFilterPropertyNames Class](#listbloomfilterpropertynames-class) | [ListCollection Class](#listcollection-class) |
| [ListCollectionPosition Class](#listcollectionposition-class) | [ListCollectionPropertyNames Class](#listcollectionpropertynames-class) | [ListCreationInformation Class](#listcreationinformation-class) |
| [ListDataSource Class](#listdatasource-class) | [ListDataValidationExceptionValue Class](#listdatavalidationexceptionvalue-class) | [ListDataValidationFailure Class](#listdatavalidationfailure-class) |
| [ListDataValidationFailureReason Enum](#listdatavalidationfailurereason-enum) | [ListDataValidationType Enum](#listdatavalidationtype-enum) | [ListExperience Enum](#listexperience-enum) |
| [ListForm Class](#listform-class) | [ListFormsAPI Class](#listformsapi-class) | [ListHomeItem Class](#listhomeitem-class) |
| [ListHomeItem2 Class](#listhomeitem2-class) | [ListHomeItem2PropertyNames Class](#listhomeitem2propertynames-class) | [ListHomeItemCollection Class](#listhomeitemcollection-class) |
| [ListItem Class](#listitem-class) | [ListItemCollection Class](#listitemcollection-class) | [ListItemCollectionPosition Class](#listitemcollectionposition-class) |
| [ListItemCollectionPropertyNames Class](#listitemcollectionpropertynames-class) | [ListItemComplianceInfo Class](#listitemcomplianceinfo-class) | [ListItemCreationInformation Class](#listitemcreationinformation-class) |
| [ListItemCreationInformationUsingPath Class](#listitemcreationinformationusingpath-class) | [ListItemDeleteParameters Class](#listitemdeleteparameters-class) | [ListItemEntityCollection Class](#listitementitycollection-class) |
| [ListItemFormUpdateValue Class](#listitemformupdatevalue-class) | [ListItemObjectPropertyNames Class](#listitemobjectpropertynames-class) | [ListItemPropertyNames Class](#listitempropertynames-class) |
| [ListItemUpdateParameters Class](#listitemupdateparameters-class) | [ListItemUpdateResults Class](#listitemupdateresults-class) | [ListItemUrlType Enum](#listitemurltype-enum) |
| [ListItemVersion Class](#listitemversion-class) | [ListItemVersionCollection Class](#listitemversioncollection-class) | [ListItemVersionCollectionPosition Class](#listitemversioncollectionposition-class) |
| [ListItemVersionCollectionPropertyNames Class](#listitemversioncollectionpropertynames-class) | [ListItemVersionObjectPropertyNames Class](#listitemversionobjectpropertynames-class) | [ListItemVersionPropertyNames Class](#listitemversionpropertynames-class) |
| [ListObjectPropertyNames Class](#listobjectpropertynames-class) | [ListPageRenderType Enum](#listpagerendertype-enum) | [ListPropertyNames Class](#listpropertynames-class) |
| [ListTemplate Class](#listtemplate-class) | [ListTemplateCollection Class](#listtemplatecollection-class) | [ListTemplatePropertyNames Class](#listtemplatepropertynames-class) |
| [ListTemplateType Enum](#listtemplatetype-enum) | [LockFileData Class](#lockfiledata-class) | [LogoAlignment Enum](#logoalignment-enum) |
| [MachineLearningSampleMeta Class](#machinelearningsamplemeta-class) | [MainLinkDetails Class](#mainlinkdetails-class) | [ManageChannelCapabilitiesRequest Class](#managechannelcapabilitiesrequest-class) |
| [MediaServiceUpdateParameters Class](#mediaserviceupdateparameters-class) | [MicroServiceManager Class](#microservicemanager-class) | [MicroServiceUtilities Class](#microserviceutilities-class) |
| [MicroServiceWorkItemAuthCryptoProvider Class](#microserviceworkitemauthcryptoprovider-class) | [MicroServiceWorkItemProperties Class](#microserviceworkitemproperties-class) | [MigrationJobProgress Class](#migrationjobprogress-class) |
| [MigrationJobState Enum](#migrationjobstate-enum) | [MigrationNameConflictBehavior Enum](#migrationnameconflictbehavior-enum) | [MobileSettings Class](#mobilesettings-class) |
| [ModernizeHomepageResult Class](#modernizehomepageresult-class) | [ModernizeHomepageResultPropertyNames Class](#modernizehomepageresultpropertynames-class) | [MountedFolderInfo Class](#mountedfolderinfo-class) |
| [MountedFolderInfoPropertyNames Class](#mountedfolderinfopropertynames-class) | [MountPoint Class](#mountpoint-class) | [MountPointInfo Class](#mountpointinfo-class) |
| [MountPointInfoPropertyNames Class](#mountpointinfopropertynames-class) | [MoveCopyOptions Class](#movecopyoptions-class) | [MoveCopyUtil Class](#movecopyutil-class) |
| [MoveOperations Enum](#moveoperations-enum) | [MultiGeoCopyParameters Class](#multigeocopyparameters-class) | [Navigation Class](#navigation-class) |
| [NavigationNode Class](#navigationnode-class) | [NavigationNodeCollection Class](#navigationnodecollection-class) | [NavigationNodeCreationInformation Class](#navigationnodecreationinformation-class) |
| [NavigationNodeObjectPropertyNames Class](#navigationnodeobjectpropertynames-class) | [NavigationNodePropertyNames Class](#navigationnodepropertynames-class) | [NavigationObjectPropertyNames Class](#navigationobjectpropertynames-class) |
| [NavigationPropertyNames Class](#navigationpropertynames-class) | [NewsCollection Class](#newscollection-class) | [NewsNotificationList Class](#newsnotificationlist-class) |
| [NgspAISettings Class](#ngspaisettings-class) | [NgspDataCollection Class](#ngspdatacollection-class) | [NgspRequestParams Class](#ngsprequestparams-class) |
| [Nucleus Class](#nucleus-class) | [ObjectSharingInformation Class](#objectsharinginformation-class) | [ObjectSharingInformationObjectPropertyNames Class](#objectsharinginformationobjectpropertynames-class) |
| [ObjectSharingInformationPropertyNames Class](#objectsharinginformationpropertynames-class) | [ObjectSharingInformationUser Class](#objectsharinginformationuser-class) | [ObjectSharingInformationUserCollection Class](#objectsharinginformationusercollection-class) |
| [ObjectSharingInformationUserObjectPropertyNames Class](#objectsharinginformationuserobjectpropertynames-class) | [ObjectSharingInformationUserPropertyNames Class](#objectsharinginformationuserpropertynames-class) | [ObjectSharingSettings Class](#objectsharingsettings-class) |
| [ObjectSharingSettingsObjectPropertyNames Class](#objectsharingsettingsobjectpropertynames-class) | [ObjectSharingSettingsPropertyNames Class](#objectsharingsettingspropertynames-class) | [OneDriveItemCollection Class](#onedriveitemcollection-class) |
| [OpenWebOptions Enum](#openweboptions-enum) | [OpenWebParameters Class](#openwebparameters-class) | [OrganizationNews Class](#organizationnews-class) |
| [OrganizationNewsSiteReference Class](#organizationnewssitereference-class) | [OutputFileFormat Enum](#outputfileformat-enum) | [OverlayColorType Enum](#overlaycolortype-enum) |
| [OverlayGradientDirection Enum](#overlaygradientdirection-enum) | [OwnedByMeParams Class](#ownedbymeparams-class) | [PageType Enum](#pagetype-enum) |
| [PeopleCollection Class](#peoplecollection-class) | [PermissionKind Enum](#permissionkind-enum) | [PersonalListsProxy Class](#personallistsproxy-class) |
| [PickerSettings Class](#pickersettings-class) | [PickerSettingsPropertyNames Class](#pickersettingspropertynames-class) | [PinnedItems Class](#pinneditems-class) |
| [PivotItem Class](#pivotitem-class) | [Placeholder Class](#placeholder-class) | [PlaceholderV2 Class](#placeholderv2-class) |
| [PolicyTipUserAction Enum](#policytipuseraction-enum) | [PolicyTipUserActionResult Enum](#policytipuseractionresult-enum) | [PortalAndOrgNewsSiteReference Class](#portalandorgnewssitereference-class) |
| [PowerPlatformEnvironment Class](#powerplatformenvironment-class) | [PowerPlatformEnvironments Class](#powerplatformenvironments-class) | [Principal Class](#principal-class) |
| [PrincipalPropertyNames Class](#principalpropertynames-class) | [PropertyValues Class](#propertyvalues-class) | [ProvisionedMigrationContainersInfo Class](#provisionedmigrationcontainersinfo-class) |
| [ProvisionedMigrationQueueInfo Class](#provisionedmigrationqueueinfo-class) | [ProvisionedTemporaryAzureContainerInfo Class](#provisionedtemporaryazurecontainerinfo-class) | [PublishModernTemplatePayload Class](#publishmoderntemplatepayload-class) |
| [PublishSnippetPayload Class](#publishsnippetpayload-class) | [PublishTemplateV2Payload Class](#publishtemplatev2payload-class) | [PushNotificationSubscriber Class](#pushnotificationsubscriber-class) |
| [PushNotificationSubscriberCollection Class](#pushnotificationsubscribercollection-class) | [PushNotificationSubscriberObjectPropertyNames Class](#pushnotificationsubscriberobjectpropertynames-class) | [PushNotificationSubscriberPropertyNames Class](#pushnotificationsubscriberpropertynames-class) |
| [QuickAccessItemCollection Class](#quickaccessitemcollection-class) | [QuickLaunchOptions Enum](#quicklaunchoptions-enum) | [RecentFileCollection Class](#recentfilecollection-class) |
| [RecentFilesParams Class](#recentfilesparams-class) | [RecentList Class](#recentlist-class) | [RecentListCollection Class](#recentlistcollection-class) |
| [RecentListPropertyNames Class](#recentlistpropertynames-class) | [RecentListProxy Class](#recentlistproxy-class) | [RecentSitesParams Class](#recentsitesparams-class) |
| [RecipientLimitsInfo Class](#recipientlimitsinfo-class) | [RecommendationCollection Class](#recommendationcollection-class) | [RecycleBinItem Class](#recyclebinitem-class) |
| [RecycleBinItemCollection Class](#recyclebinitemcollection-class) | [RecycleBinItemCollectionPropertyNames Class](#recyclebinitemcollectionpropertynames-class) | [RecycleBinItemObjectPropertyNames Class](#recyclebinitemobjectpropertynames-class) |
| [RecycleBinItemPropertyNames Class](#recyclebinitempropertynames-class) | [RecycleBinItemState Enum](#recyclebinitemstate-enum) | [RecycleBinItemType Enum](#recyclebinitemtype-enum) |
| [RecycleBinOrderBy Enum](#recyclebinorderby-enum) | [RecycleBinQueryInformation Class](#recyclebinqueryinformation-class) | [RegionalSettings Class](#regionalsettings-class) |
| [RegionalSettingsObjectPropertyNames Class](#regionalsettingsobjectpropertynames-class) | [RegionalSettingsPropertyNames Class](#regionalsettingspropertynames-class) | [RelatedField Class](#relatedfield-class) |
| [RelatedFieldCollection Class](#relatedfieldcollection-class) | [RelatedFieldObjectPropertyNames Class](#relatedfieldobjectpropertynames-class) | [RelatedFieldPropertyNames Class](#relatedfieldpropertynames-class) |
| [RelatedItem Class](#relateditem-class) | [RelatedItemManager Class](#relateditemmanager-class) | [RelationshipDeleteBehaviorType Enum](#relationshipdeletebehaviortype-enum) |
| [RemoteWeb Class](#remoteweb-class) | [RemoteWebObjectPropertyNames Class](#remotewebobjectpropertynames-class) | [RemoteWebPropertyNames Class](#remotewebpropertynames-class) |
| [RenderListContextMenuDataParameters Class](#renderlistcontextmenudataparameters-class) | [RenderListDataOptions Enum](#renderlistdataoptions-enum) | [RenderListDataOverrideParameters Class](#renderlistdataoverrideparameters-class) |
| [RenderListDataParameters Class](#renderlistdataparameters-class) | [RenderListFilterDataParameters Class](#renderlistfilterdataparameters-class) | [RenderListFormDataOptions Enum](#renderlistformdataoptions-enum) |
| [RenderListItemDataOptions Enum](#renderlistitemdataoptions-enum) | [RequestContext Class](#requestcontext-class) | [RequestContextObjectPropertyNames Class](#requestcontextobjectpropertynames-class) |
| [RequestResourceConstants Class](#requestresourceconstants-class) | [RequestResources Class](#requestresources-class) | [RequestType Enum](#requesttype-enum) |
| [RequestUserContext Class](#requestusercontext-class) | [RequestUserContextObjectPropertyNames Class](#requestusercontextobjectpropertynames-class) | [RequestVariable Class](#requestvariable-class) |
| [RequestVariablePropertyNames Class](#requestvariablepropertynames-class) | [ResourcePath Class](#resourcepath-class) | [ResourceVisualization Class](#resourcevisualization-class) |
| [RestrictAccessControlUpdate Class](#restrictaccesscontrolupdate-class) | [RestrictContentOrgWidePolicyUpdate Class](#restrictcontentorgwidepolicyupdate-class) | [ReviewerInfo Class](#reviewerinfo-class) |
| [RoleAssignment Class](#roleassignment-class) | [RoleAssignmentCollection Class](#roleassignmentcollection-class) | [RoleAssignmentCollectionObjectPropertyNames Class](#roleassignmentcollectionobjectpropertynames-class) |
| [RoleAssignmentObjectPropertyNames Class](#roleassignmentobjectpropertynames-class) | [RoleAssignmentPropertyNames Class](#roleassignmentpropertynames-class) | [RoleDefinition Class](#roledefinition-class) |
| [RoleDefinitionBindingCollection Class](#roledefinitionbindingcollection-class) | [RoleDefinitionCollection Class](#roledefinitioncollection-class) | [RoleDefinitionCreationInformation Class](#roledefinitioncreationinformation-class) |
| [RoleDefinitionPropertyNames Class](#roledefinitionpropertynames-class) | [RoleType Enum](#roletype-enum) | [RuleOverrideOptions Enum](#ruleoverrideoptions-enum) |
| [RulesAssignmentModel Class](#rulesassignmentmodel-class) | [RulesAssignmentModelResponse Class](#rulesassignmentmodelresponse-class) | [RulesController Class](#rulescontroller-class) |
| [RulesDefinition Class](#rulesdefinition-class) | [RulesDefinitionGroup Class](#rulesdefinitiongroup-class) | [RulesProperties Class](#rulesproperties-class) |
| [RulesRisk Enum](#rulesrisk-enum) | [RulesValidationAction Enum](#rulesvalidationaction-enum) | [RulesValidationController Class](#rulesvalidationcontroller-class) |
| [RulesValidationEntryRequest Class](#rulesvalidationentryrequest-class) | [RulesValidationEntryResponse Class](#rulesvalidationentryresponse-class) | [SandboxedCodeActivationCapabilities Enum](#sandboxedcodeactivationcapabilities-enum) |
| [ScriptSafeDomain Class](#scriptsafedomain-class) | [ScriptSafeDomainEntityData Class](#scriptsafedomainentitydata-class) | [ScriptSafeExternalEmbedding Enum](#scriptsafeexternalembedding-enum) |
| [ScriptTypeFactory Class](#scripttypefactory-class) | [SearchBoxInNavBarType Enum](#searchboxinnavbartype-enum) | [SearchResultItemCollection Class](#searchresultitemcollection-class) |
| [SearchScopeType Enum](#searchscopetype-enum) | [SecurableObject Class](#securableobject-class) | [SecurableObjectObjectPropertyNames Class](#securableobjectobjectpropertynames-class) |
| [SecurableObjectPropertyNames Class](#securableobjectpropertynames-class) | [SemanticSearchEnqueueProxy Class](#semanticsearchenqueueproxy-class) | [SensitivityLabelCollection Class](#sensitivitylabelcollection-class) |
| [SensitivityLabelInfo Class](#sensitivitylabelinfo-class) | [SensitivityLabelWorkItemType Enum](#sensitivitylabelworkitemtype-enum) | [ServerSettings Class](#serversettings-class) |
| [SharedWithMeItemCollection Class](#sharedwithmeitemcollection-class) | [SharedWithUser Class](#sharedwithuser-class) | [SharedWithUserCollection Class](#sharedwithusercollection-class) |
| [SharePointIds Class](#sharepointids-class) | [SharePointSharingSettings Class](#sharepointsharingsettings-class) | [SharePointSharingSettingsObjectPropertyNames Class](#sharepointsharingsettingsobjectpropertynames-class) |
| [SharePointSharingSettingsPropertyNames Class](#sharepointsharingsettingspropertynames-class) | [SharingLinkAclState Enum](#sharinglinkaclstate-enum) | [SharingLinkData Class](#sharinglinkdata-class) |
| [SharingLinkInfo Class](#sharinglinkinfo-class) | [SharingLinkKind Enum](#sharinglinkkind-enum) | [SharingLinkStatus Enum](#sharinglinkstatus-enum) |
| [SharingOperationStatusCode Enum](#sharingoperationstatuscode-enum) | [SharingPermissionInformation Class](#sharingpermissioninformation-class) | [SharingPermissionInformationCollection Class](#sharingpermissioninformationcollection-class) |
| [SharingPermissionInformationPropertyNames Class](#sharingpermissioninformationpropertynames-class) | [SharingPermissionKind Enum](#sharingpermissionkind-enum) | [SharingResult Class](#sharingresult-class) |
| [SharingResultObjectPropertyNames Class](#sharingresultobjectpropertynames-class) | [SharingResultPropertyNames Class](#sharingresultpropertynames-class) | [SharingState Enum](#sharingstate-enum) |
| [SharingUserCollection Class](#sharingusercollection-class) | [ShowInFiltersPaneStatus Enum](#showinfilterspanestatus-enum) | [Site Class](#site-class) |
| [SiteAISettings Class](#siteaisettings-class) | [SiteAISettingsRequest Class](#siteaisettingsrequest-class) | [SiteObjectPropertyNames Class](#siteobjectpropertynames-class) |
| [SitePageCreationMode Enum](#sitepagecreationmode-enum) | [SitePropertyNames Class](#sitepropertynames-class) | [SiteTemplate Class](#sitetemplate-class) |
| [SiteThemes Class](#sitethemes-class) | [SiteUrl Class](#siteurl-class) | [SiteVersionPolicyManager Class](#siteversionpolicymanager-class) |
| [SiteVersionPolicyManagerObjectPropertyNames Class](#siteversionpolicymanagerobjectpropertynames-class) | [SiteVersionPolicyManagerPropertyNames Class](#siteversionpolicymanagerpropertynames-class) | [SmartCache Class](#smartcache-class) |
| [SmartTemplateContentType Class](#smarttemplatecontenttype-class) | [Snippet Class](#snippet-class) | [SPAgreementResults Class](#spagreementresults-class) |
| [SPAgreementsSite Class](#spagreementssite-class) | [SPAgreementState Enum](#spagreementstate-enum) | [SPAIPLabelExtractionStatus Enum](#spaiplabelextractionstatus-enum) |
| [SPChangeActivityType Enum](#spchangeactivitytype-enum) | [SPClientUtility Class](#spclientutility-class) | [SPDataLeakagePreventionStatusInfo Class](#spdataleakagepreventionstatusinfo-class) |
| [SPDataLeakagePreventionStatusInfoPropertyNames Class](#spdataleakagepreventionstatusinfopropertynames-class) | [SpecialFolderType Enum](#specialfoldertype-enum) | [SPEffectiveInformationRightsManagementSettingsSource Enum](#speffectiveinformationrightsmanagementsettingssource-enum) |
| [SPFocalPoint Class](#spfocalpoint-class) | [SPHSite Class](#sphsite-class) | [SPHSiteReference Class](#sphsitereference-class) |
| [SPImageItem Class](#spimageitem-class) | [SPIndirectB2BCollabMode Enum](#spindirectb2bcollabmode-enum) | [SPInvitationCreationResult Class](#spinvitationcreationresult-class) |
| [SPLargeOperation Class](#splargeoperation-class) | [SPLargeOperationPropertyNames Class](#splargeoperationpropertynames-class) | [SPListItemVersionChange Class](#splistitemversionchange-class) |
| [SPListRule Class](#splistrule-class) | [SPMigrationJobStatus Class](#spmigrationjobstatus-class) | [SPMigrationJobStatusCollection Class](#spmigrationjobstatuscollection-class) |
| [SPMigrationJobStatusPropertyNames Class](#spmigrationjobstatuspropertynames-class) | [SPMoveAndShareFileInfo Class](#spmoveandsharefileinfo-class) | [SPNavigationFlags Enum](#spnavigationflags-enum) |
| [SPOpenBinaryOptions Enum](#spopenbinaryoptions-enum) | [SPPlaylist Class](#spplaylist-class) | [SPPlaylist_Subscriber Class](#spplaylist-subscriber-class) |
| [SPPlaylist_SubscriberPropertyNames Class](#spplaylist-subscriberpropertynames-class) | [SPResourceEntry Class](#spresourceentry-class) | [SPResourceLCIDSource Enum](#spresourcelcidsource-enum) |
| [SPRuleAction Class](#spruleaction-class) | [SPRuleUserInfo Class](#spruleuserinfo-class) | [SPScriptSafeDomainsCollection Class](#spscriptsafedomainscollection-class) |
| [SPSensivityLabelAssignmentMethod Enum](#spsensivitylabelassignmentmethod-enum) | [SPSiteMembershipIndicator Enum](#spsitemembershipindicator-enum) | [SPSiteMoveState Enum](#spsitemovestate-enum) |
| [SPTeamChannelCapabilities Class](#spteamchannelcapabilities-class) | [SPTeamsChannelType Enum](#spteamschanneltype-enum) | [SPVariantThemeType Enum](#spvariantthemetype-enum) |
| [SPVirusCheckStatus Enum](#spviruscheckstatus-enum) | [StorageMetrics Class](#storagemetrics-class) | [StorageMetricsPropertyNames Class](#storagemetricspropertynames-class) |
| [SubwebQuery Class](#subwebquery-class) | [SuggestedSitesParams Class](#suggestedsitesparams-class) | [SyntexCustomModelDeploymentModelInfo Class](#syntexcustommodeldeploymentmodelinfo-class) |
| [SyntexCustomModelDeploymentProperties Class](#syntexcustommodeldeploymentproperties-class) | [SyntexCustomModelEndpointType Enum](#syntexcustommodelendpointtype-enum) | [SyntexCustomModelScenario Enum](#syntexcustommodelscenario-enum) |
| [SyntexCustomModelSetting Class](#syntexcustommodelsetting-class) | [SyntexCustomModelTaskType Enum](#syntexcustommodeltasktype-enum) | [TabItem Class](#tabitem-class) |
| [TargetedSiteDetails Class](#targetedsitedetails-class) | [TeamChannel Class](#teamchannel-class) | [TeamChannelManager Class](#teamchannelmanager-class) |
| [TeamChannelPropertyNames Class](#teamchannelpropertynames-class) | [TeamSiteData Class](#teamsitedata-class) | [TeamSiteDataPropertyNames Class](#teamsitedatapropertynames-class) |
| [TemplateController Class](#templatecontroller-class) | [TemplateFileType Enum](#templatefiletype-enum) | [TemplateMetaData Class](#templatemetadata-class) |
| [TemplatizationMetaData Class](#templatizationmetadata-class) | [TemporaryFolderFileInfo Class](#temporaryfolderfileinfo-class) | [TenantAppInformation Class](#tenantappinformation-class) |
| [TenantAppInstance Class](#tenantappinstance-class) | [TenantAppInstancePropertyNames Class](#tenantappinstancepropertynames-class) | [TenantAppUtility Class](#tenantapputility-class) |
| [TenantDataLossPreventionQuarantineSettings Class](#tenantdatalosspreventionquarantinesettings-class) | [TenantDataLossPreventionQuarantineSettingsPropertyNames Class](#tenantdatalosspreventionquarantinesettingspropertynames-class) | [TenantSettings Class](#tenantsettings-class) |
| [TenantSettingsPropertyNames Class](#tenantsettingspropertynames-class) | [TenantThemes Class](#tenantthemes-class) | [ThemeData Class](#themedata-class) |
| [ThemeInfo Class](#themeinfo-class) | [ThemeInfoPropertyNames Class](#themeinfopropertynames-class) | [ThemeSource Enum](#themesource-enum) |
| [ThreadEngagementData Class](#threadengagementdata-class) | [TimeZone Class](#timezone-class) | [TimeZoneCollection Class](#timezonecollection-class) |
| [TimeZoneInformation Class](#timezoneinformation-class) | [TimeZonePropertyNames Class](#timezonepropertynames-class) | [UpdateAgreementESignConfigPayload Class](#updateagreementesignconfigpayload-class) |
| [UpdateAgreementMetaDataPayload Class](#updateagreementmetadatapayload-class) | [UpdateAgreementStatePayload Class](#updateagreementstatepayload-class) | [UpdateTemplateInfo Class](#updatetemplateinfo-class) |
| [UpdateTemplateInfoV2 Class](#updatetemplateinfov2-class) | [UpdateUploadedAgreementMetadataPayload Class](#updateuploadedagreementmetadatapayload-class) | [UpgradeInfo Class](#upgradeinfo-class) |
| [UpgradeStatus Enum](#upgradestatus-enum) | [UpgradeType Enum](#upgradetype-enum) | [UploadDocumentInfo Class](#uploaddocumentinfo-class) |
| [UrlFieldFormatType Enum](#urlfieldformattype-enum) | [UrlTarget Enum](#urltarget-enum) | [UrlZone Enum](#urlzone-enum) |
| [UsageInfo Class](#usageinfo-class) | [User Class](#user-class) | [UserCollection Class](#usercollection-class) |
| [UserCreationInformation Class](#usercreationinformation-class) | [UserCustomAction Class](#usercustomaction-class) | [UserCustomActionCollection Class](#usercustomactioncollection-class) |
| [UserCustomActionObjectPropertyNames Class](#usercustomactionobjectpropertynames-class) | [UserCustomActionPropertyNames Class](#usercustomactionpropertynames-class) | [UserCustomActionRegistrationType Enum](#usercustomactionregistrationtype-enum) |
| [UserCustomActionScope Enum](#usercustomactionscope-enum) | [UserIdInfo Class](#useridinfo-class) | [UserObjectPropertyNames Class](#userobjectpropertynames-class) |
| [UserPropertyNames Class](#userpropertynames-class) | [UserResource Class](#userresource-class) | [UserResourceScope Enum](#userresourcescope-enum) |
| [UserResourceType Enum](#userresourcetype-enum) | [UserSharingCapabilities Enum](#usersharingcapabilities-enum) | [ValidationActionType Enum](#validationactiontype-enum) |
| [VersionPolicyManager Class](#versionpolicymanager-class) | [VersionPolicyManagerPropertyNames Class](#versionpolicymanagerpropertynames-class) | [VersionPolicySelectionParameters Class](#versionpolicyselectionparameters-class) |
| [VersionPolicyTrimMode Enum](#versionpolicytrimmode-enum) | [View Class](#view-class) | [ViewCollection Class](#viewcollection-class) |
| [ViewCreationInformation Class](#viewcreationinformation-class) | [ViewFieldCollection Class](#viewfieldcollection-class) | [ViewFieldCollectionPropertyNames Class](#viewfieldcollectionpropertynames-class) |
| [ViewObjectPropertyNames Class](#viewobjectpropertynames-class) | [ViewPropertyNames Class](#viewpropertynames-class) | [ViewScope Enum](#viewscope-enum) |
| [ViewType Enum](#viewtype-enum) | [Visualization Class](#visualization-class) | [VisualizationAppInfo Class](#visualizationappinfo-class) |
| [VisualizationAppMappedViewCollection Class](#visualizationappmappedviewcollection-class) | [VisualizationAppSynchronizationResult Class](#visualizationappsynchronizationresult-class) | [VisualizationAppSynchronizationResultObjectPropertyNames Class](#visualizationappsynchronizationresultobjectpropertynames-class) |
| [VisualizationAppSynchronizationResultPropertyNames Class](#visualizationappsynchronizationresultpropertynames-class) | [VisualizationAppSynchronizationStatus Enum](#visualizationappsynchronizationstatus-enum) | [VisualizationAppTarget Enum](#visualizationapptarget-enum) |
| [VisualizationField Class](#visualizationfield-class) | [VisualizationStyleSet Class](#visualizationstyleset-class) | [VisualizationType Enum](#visualizationtype-enum) |
| [VivaConnectionsLicense Class](#vivaconnectionslicense-class) | [VivaConnectionsUrlConfiguration Class](#vivaconnectionsurlconfiguration-class) | [Web Class](#web-class) |
| [WebCollection Class](#webcollection-class) | [WebCreationInformation Class](#webcreationinformation-class) | [WebInformation Class](#webinformation-class) |
| [WebInformationPropertyNames Class](#webinformationpropertynames-class) | [WebObjectPropertyNames Class](#webobjectpropertynames-class) | [WebPropertyNames Class](#webpropertynames-class) |
| [WebProxy Class](#webproxy-class) | [WebRequestInfo Class](#webrequestinfo-class) | [WebResponseInfo Class](#webresponseinfo-class) |
| [WebTemplate Class](#webtemplate-class) | [WebTemplateCollection Class](#webtemplatecollection-class) | [WebTemplatePropertyNames Class](#webtemplatepropertynames-class) |
| [WorkflowConfigurationCreateRequest Class](#workflowconfigurationcreaterequest-class) | [WorkflowConfigurationEditRequest Class](#workflowconfigurationeditrequest-class) | [WorkflowConfigurationResponse Class](#workflowconfigurationresponse-class) |
| [WorkflowConfigurationSearchFilters Class](#workflowconfigurationsearchfilters-class) | [FeatureScope Enum](#featurescope-enum) | [MnAGroupConnectedPreValidationCheckResult Enum](#mnagroupconnectedprevalidationcheckresult-enum) |
| [MnALicenseType Enum](#mnalicensetype-enum) | [MnAStatusCode Enum](#mnastatuscode-enum) | [MnATenantIdentityMapCallCorrectnessCheckResult Enum](#mnatenantidentitymapcallcorrectnesscheckresult-enum) |
| [MnAUserLicenseCheckResult Enum](#mnauserlicensecheckresult-enum) | [MnAWorkManagerContentType Enum](#mnaworkmanagercontenttype-enum) | [OrgRelationRole Enum](#orgrelationrole-enum) |
| [OrgRelationScenario Enum](#orgrelationscenario-enum) | [OrgRelationState Enum](#orgrelationstate-enum) | [OrgRelationVerificationStatus Enum](#orgrelationverificationstatus-enum) |
| [PartnerCompanyIdLookupStatus Enum](#partnercompanyidlookupstatus-enum) | [SPBlockDownloadFileTypeId Enum](#spblockdownloadfiletypeid-enum) | [TenantIdentityMapItemType Enum](#tenantidentitymapitemtype-enum) |
| [TenantIdentityMappingGroupField Enum](#tenantidentitymappinggroupfield-enum) | [TenantIdentityMappingGroupType Enum](#tenantidentitymappinggrouptype-enum) | [TenantIdentityMappingUserField Enum](#tenantidentitymappinguserfield-enum) |
| [TenantIdentityMappingUserType Enum](#tenantidentitymappingusertype-enum) | [TenantIdentityMigrationState Enum](#tenantidentitymigrationstate-enum) | [TenantIdentityMigrationStatus Enum](#tenantidentitymigrationstatus-enum) |
| [TenantStoreIdentityMigrationProperty Enum](#tenantstoreidentitymigrationproperty-enum) | [AnalyticsUsageEntry Class](#analyticsusageentry-class) | [EventTypeId Enum](#eventtypeid-enum) |
| [AccessTokenOptionalClaim Class](#accesstokenoptionalclaim-class) | [AccessTokenOptionalClaimPropertyNames Class](#accesstokenoptionalclaimpropertynames-class) | [NativeClient Class](#nativeclient-class) |
| [ClickManager Class](#clickmanager-class) | [PageImpressionClient Class](#pageimpressionclient-class) | [TargetedSiteFlags Enum](#targetedsiteflags-enum) |
| [EngageDistributionInfo Class](#engagedistributioninfo-class) | [BlockDownloadLinksFileType Enum](#blockdownloadlinksfiletype-enum) | [DocumentSharingManager Class](#documentsharingmanager-class) |
| [MainLinkAudience Enum](#mainlinkaudience-enum) | [RemoveItemsFromSharedWithMeViewErrorCode Enum](#removeitemsfromsharedwithmeviewerrorcode-enum) | [Role Enum](#role-enum) |
| [SharedObjectType Enum](#sharedobjecttype-enum) | [SharedWithMeViewItemRemovalResult Class](#sharedwithmeviewitemremovalresult-class) | [SharingDomainRestrictionMode Enum](#sharingdomainrestrictionmode-enum) |
| [SharingEntityResultReason Enum](#sharingentityresultreason-enum) | [SharingLinkExpressOptions Enum](#sharinglinkexpressoptions-enum) | [SharingScope Enum](#sharingscope-enum) |
| [SharingSettingPolicyType Enum](#sharingsettingpolicytype-enum) | [SharingVariant Enum](#sharingvariant-enum) | [UserRoleAssignment Class](#userroleassignment-class) |
| [UserSharingResult Class](#usersharingresult-class) | [WebSharingManager Class](#websharingmanager-class) | [SiteHealthResult Class](#sitehealthresult-class) |
| [SiteHealthStatusType Enum](#sitehealthstatustype-enum) | [SiteHealthSummary Class](#sitehealthsummary-class) | [SiteHealthSummaryPropertyNames Class](#sitehealthsummarypropertynames-class) |
| [ArchiveStatusType Enum](#archivestatustype-enum) | [AutofillColumnInfo Class](#autofillcolumninfo-class) | [DateTimeFormat Enum](#datetimeformat-enum) |
| [EmailProperties Class](#emailproperties-class) | [FileHandlerWopiProperties Class](#filehandlerwopiproperties-class) | [FileHandlerWopiPropertiesPropertyNames Class](#filehandlerwopipropertiespropertynames-class) |
| [IconSize Enum](#iconsize-enum) | [JsonTheme Class](#jsontheme-class) | [KnowledgeAgentScopeMode Enum](#knowledgeagentscopemode-enum) |
| [LLMColumnInfo Class](#llmcolumninfo-class) | [LogAppErrorResult Enum](#logapperrorresult-enum) | [PolicyLicenseUtilities Class](#policylicenseutilities-class) |
| [PrincipalInfo Class](#principalinfo-class) | [PrincipalSource Enum](#principalsource-enum) | [PrincipalType Enum](#principaltype-enum) |
| [SmartWikiEntryScopeValue Enum](#smartwikientryscopevalue-enum) | [SPSocialSwitch Class](#spsocialswitch-class) | [SPWOPIFrameAction Enum](#spwopiframeaction-enum) |
| [SyntexSiteScopeContentCenterMode Enum](#syntexsitescopecontentcentermode-enum) | [ThemingOptions Class](#themingoptions-class) | [UploadStatus Class](#uploadstatus-class) |
| [UploadStatusPropertyNames Class](#uploadstatuspropertynames-class) | [Utility Class](#utility-class) | [WebAppExtUrlPair Class](#webappexturlpair-class) |
| [WebAppUrlsByAction Class](#webappurlsbyaction-class) | [WikiPageCreationInformation Class](#wikipagecreationinformation-class) | [WopiHostUtility Class](#wopihostutility-class) |
| [WopiProperties Class](#wopiproperties-class) | [WopiPropertiesPropertyNames Class](#wopipropertiespropertynames-class) | [WopiWebAppProperties Class](#wopiwebappproperties-class) |
| [LimitedWebPartManager Class](#limitedwebpartmanager-class) | [LimitedWebPartManagerObjectPropertyNames Class](#limitedwebpartmanagerobjectpropertynames-class) | [LimitedWebPartManagerPropertyNames Class](#limitedwebpartmanagerpropertynames-class) |
| [PersonalizationScope Enum](#personalizationscope-enum) | [TileData Class](#tiledata-class) | [WebPart Class](#webpart-class) |
| [WebPartDefinition Class](#webpartdefinition-class) | [WebPartDefinitionCollection Class](#webpartdefinitioncollection-class) | [WebPartDefinitionObjectPropertyNames Class](#webpartdefinitionobjectpropertynames-class) |
| [WebPartDefinitionPropertyNames Class](#webpartdefinitionpropertynames-class) | [WebPartExportMode Enum](#webpartexportmode-enum) | [WebPartObjectPropertyNames Class](#webpartobjectpropertynames-class) |
| [WebPartPropertyNames Class](#webpartpropertynames-class) | [WorkflowAssociation Class](#workflowassociation-class) | [WorkflowAssociationCollection Class](#workflowassociationcollection-class) |
| [WorkflowAssociationCreationInformation Class](#workflowassociationcreationinformation-class) | [WorkflowAssociationPropertyNames Class](#workflowassociationpropertynames-class) | [WorkflowTemplate Class](#workflowtemplate-class) |
| [WorkflowTemplateCollection Class](#workflowtemplatecollection-class) | [WorkflowTemplatePropertyNames Class](#workflowtemplatepropertynames-class) | [DependencyPropertyType Enum](#dependencypropertytype-enum) |
| [HostedApp Class](#hostedapp-class) | [HostedAppAddResponse Class](#hostedappaddresponse-class) | [HostedAppAddResponsePropertyNames Class](#hostedappaddresponsepropertynames-class) |
| [HostedAppsManager Class](#hostedappsmanager-class) | [Spfx3rdPartyCustomPrincipalInfo Class](#spfx3rdpartycustomprincipalinfo-class) | [Spfx3rdPartyCustomPrincipalInfoPropertyNames Class](#spfx3rdpartycustomprincipalinfopropertynames-class) |
| [StorageEntity Class](#storageentity-class) | [StorageEntityPropertyNames Class](#storageentitypropertynames-class) | [CommentsDisabledScope Enum](#commentsdisabledscope-enum) |
| [SPActiveContainerCollection Class](#spactivecontainercollection-class) | [SPActiveContainerMemberProperties Class](#spactivecontainermemberproperties-class) | [SPActiveContainerProperties Class](#spactivecontainerproperties-class) |
| [SPContainerReadOnlyReason Enum](#spcontainerreadonlyreason-enum) | [TemplateAPI Class](#templateapi-class) | [DocumentField Class](#documentfield-class) |
| [Template Class](#template-class) | [AddTemplateFieldsRequest Class](#addtemplatefieldsrequest-class) | [CreateTemplateRequest Class](#createtemplaterequest-class) |
| [CreateTemplateUsingStreamRequest Class](#createtemplateusingstreamrequest-class) | [DocumentLocation Class](#documentlocation-class) | [FieldInput Class](#fieldinput-class) |
| [FieldsVersionType Enum](#fieldsversiontype-enum) | [FieldUpdate Class](#fieldupdate-class) | [FileReference Class](#filereference-class) |
| [UpdateTemplateFieldRequest Class](#updatetemplatefieldrequest-class) | [ContentControlStdContent Class](#contentcontrolstdcontent-class) | [ShortcutInformation Class](#shortcutinformation-class) |
| [NewsSourceType Enum](#newssourcetype-enum) | [OOBContentChoice Enum](#oobcontentchoice-enum) | [VivaExperienceType Enum](#vivaexperiencetype-enum) |
| [AddAuditTrailEntryModel Class](#addaudittrailentrymodel-class) | [CancelAgreementModel Class](#cancelagreementmodel-class) | [CompleteAgreementModelV4 Class](#completeagreementmodelv4-class) |
| [CreateAgreementModelV2 Class](#createagreementmodelv2-class) | [DeclineAgreementModel Class](#declineagreementmodel-class) | [InitializeAgreementModel Class](#initializeagreementmodel-class) |
| [InitializeWriteBackModel Class](#initializewritebackmodel-class) | [SignAgreementModel Class](#signagreementmodel-class) | [UpdateAuditTrailEntryModel Class](#updateaudittrailentrymodel-class) |
| [UpdateWriteBackFileModel Class](#updatewritebackfilemodel-class) | [WriteBackLocationModel Class](#writebacklocationmodel-class) | [ErrorCode Enum](#errorcode-enum) |
| [FileStatus Class](#filestatus-class) | [FileStatusPropertyNames Class](#filestatuspropertynames-class) | [RemovedStatus Class](#removedstatus-class) |
| [RemovedStatusPropertyNames Class](#removedstatuspropertynames-class) | [GroupSiteRelationship Enum](#groupsiterelationship-enum) | [BaseGptRequestOptions Class](#basegptrequestoptions-class) |
| [BaseGptResponse Class](#basegptresponse-class) | [ChatGptRequestOptions Class](#chatgptrequestoptions-class) | [ChatGptResponse Class](#chatgptresponse-class) |
| [ChatGptResponseChoice Class](#chatgptresponsechoice-class) | [ChatMessageRole Enum](#chatmessagerole-enum) | [ContentPart Class](#contentpart-class) |
| [GptAsyncExecuteResponse Class](#gptasyncexecuteresponse-class) | [GptAsyncSubmitResponse Class](#gptasyncsubmitresponse-class) | [GptEmbeddingsRequestOptions Class](#gptembeddingsrequestoptions-class) |
| [GptEmbeddingsResponse Class](#gptembeddingsresponse-class) | [GptEmbeddingsResponseData Class](#gptembeddingsresponsedata-class) | [GptRequestOptions Class](#gptrequestoptions-class) |
| [GptResponse Class](#gptresponse-class) | [GptResponseChoice Class](#gptresponsechoice-class) | [GptResponseUsage Class](#gptresponseusage-class) |
| [ImageContentPart Class](#imagecontentpart-class) | [ImageUrl Class](#imageurl-class) | [MessageEntry Class](#messageentry-class) |
| [PromptTokenDetails Class](#prompttokendetails-class) | [StickyRoutingOptions Class](#stickyroutingoptions-class) | [TextContentPart Class](#textcontentpart-class) |
| [DocumentPublishRequest Class](#documentpublishrequest-class) | [DocumentPublishResponse Class](#documentpublishresponse-class) | [DocumentUnpublishRequest Class](#documentunpublishrequest-class) |
| [DocumentUnpublishResponse Class](#documentunpublishresponse-class) | [SiteCollectionAppCatalogAllowedCollection Class](#sitecollectionappcatalogallowedcollection-class) | [SiteCollectionAppCatalogAllowedItem Class](#sitecollectionappcatalogalloweditem-class) |
| [SiteCollectionAppCatalogAllowedItemPropertyNames Class](#sitecollectionappcatalogalloweditempropertynames-class) | [SiteCollectionCorporateCatalogAccessor Class](#sitecollectioncorporatecatalogaccessor-class) | [SPAddinInstanceInfo Class](#spaddininstanceinfo-class) |
| [SPAddinPermissionFailedInfo Class](#spaddinpermissionfailedinfo-class) | [SPAddinPermissionInfo Class](#spaddinpermissioninfo-class) | [SPAddinPermissionRequest Class](#spaddinpermissionrequest-class) |
| [SPAddinPermissionResponse Class](#spaddinpermissionresponse-class) | [SPAddinPrincipalInfo Class](#spaddinprincipalinfo-class) | [SPAppAddAndDeployResponseInfomation Class](#spappaddanddeployresponseinfomation-class) |
| [SPAvailableAddinsResponse Class](#spavailableaddinsresponse-class) | [SPErrorWithServerRelativeUrl Class](#sperrorwithserverrelativeurl-class) | [SPFailToTriggerUninstallAddinJobResponse Class](#spfailtotriggeruninstalladdinjobresponse-class) |
| [SPGetAddinPrincipalsResponse Class](#spgetaddinprincipalsresponse-class) | [SPSiteCollectionScopedPermissionInfo Class](#spsitecollectionscopedpermissioninfo-class) | [SPStoreAppCreateByIdInformation Class](#spstoreappcreatebyidinformation-class) |
| [SPStoreAppRequestInformation Class](#spstoreapprequestinformation-class) | [SPStoreAppResponseInformation Class](#spstoreappresponseinformation-class) | [SPTenantScopedPermissionInfo Class](#sptenantscopedpermissioninfo-class) |
| [SPTriggeredUninstallAddinJobResponse Class](#sptriggereduninstalladdinjobresponse-class) | [SPUninstallAddinErrorDetail Class](#spuninstalladdinerrordetail-class) | [SPUninstallAddinJobDetail Class](#spuninstalladdinjobdetail-class) |
| [SPUninstallAddinResponse Class](#spuninstalladdinresponse-class) | [StoreAppCreationInformation Class](#storeappcreationinformation-class) | [TeamsPackageDownload Class](#teamspackagedownload-class) |
| [TenantCorporateCatalogAccessor Class](#tenantcorporatecatalogaccessor-class) | [TenantCorporateCatalogAccessorObjectPropertyNames Class](#tenantcorporatecatalogaccessorobjectpropertynames-class) | [NavigationSource Enum](#navigationsource-enum) |
| [Document Class](#document-class) | [DocumentReference Class](#documentreference-class) | [Folder Class](#folder-class) |
| [Item Class](#item-class) | [ItemReference Class](#itemreference-class) | [ItemsList Class](#itemslist-class) |
| [Library Class](#library-class) | [NavigatableItem Class](#navigatableitem-class) | [NewsArticle Class](#newsarticle-class) |
| [NewsSourceType Enum](#newssourcetype-enum) | [NewsType Enum](#newstype-enum) | [Person Class](#person-class) |
| [PersonReference Class](#personreference-class) | [SerializableType Class](#serializabletype-class) | [SPOSite Class](#sposite-class) |
| [SPOSiteReference Class](#spositereference-class) | [SPOSocialListFollowedSiteItem Class](#sposociallistfollowedsiteitem-class) | [AppDetails Class](#appdetails-class) |
| [AppDetailsPropertyNames Class](#appdetailspropertynames-class) | [AppIconInfo Class](#appiconinfo-class) | [AppIconInfoPropertyNames Class](#appiconinfopropertynames-class) |
| [HomeSiteConfigurationParam Class](#homesiteconfigurationparam-class) | [TargetedLicenseType Enum](#targetedlicensetype-enum) | [SPSharingWorkItemAuthCryptoProvider Class](#spsharingworkitemauthcryptoprovider-class) |
| [BAAAErrorCode Enum](#baaaerrorcode-enum) | [BAAATaskConcurrencePolicy Enum](#baaataskconcurrencepolicy-enum) | [BAAATaskType Enum](#baaatasktype-enum) |
| [ItemProviderType Enum](#itemprovidertype-enum) | [ResponseStatus Enum](#responsestatus-enum) | [OperationType Enum](#operationtype-enum) |
| [SmartCacheItem Class](#smartcacheitem-class) | [SmartCacheItemPropertyNames Class](#smartcacheitempropertynames-class) | [SPStartUtilitiesProxy Class](#spstartutilitiesproxy-class) |
| [TenantCdnUrl Class](#tenantcdnurl-class) | [SiteScriptStore Enum](#sitescriptstore-enum) | [ModuleLink Class](#modulelink-class) |
| [ResourceManifestInformation Class](#resourcemanifestinformation-class) | [ResourceManifestInformationPropertyNames Class](#resourcemanifestinformationpropertynames-class) |   |
## EntityInstanceIdEncoder Class

Namespace: Microsoft.BusinessData.Infrastructure



### Methods

| Name | Returns | Summary |
|---|---|---|
| **EncodeEntityInstanceId(ClientRuntimeContext context, Object[] subIdentifiers)** | ClientResult<string> |  |
## ExternalSubscriptionStore Class

Namespace: Microsoft.BusinessData.Infrastructure

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ExternalSubscriptionStore(ClientRuntimeContext context, [Web](#web-class) web)** |  |
| **ExternalSubscriptionStore(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **IndexStore()** | void |  |
## AppBdcCatalog Class

Namespace: Microsoft.BusinessData.MetadataModel

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **AppBdcCatalog(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetConnectionId(string lobSystemName, string lobSystemInstanceName)** | ClientResult<string> |  |
| **GetEntity(string namespace, string name)** | [Entity](#entity-class) |  |
| **GetLobSystemInstanceProperty(string lobSystemName, string lobSystemInstanceName, string propertyName)** | ClientResult<string> |  |
| **GetLobSystemProperty(string lobSystemName, string propertyName)** | ClientResult<string> |  |
| **GetPermissibleConnections()** | ClientArrayResult<string> |  |
| **SetConnectionId(string lobSystemName, string lobSystemInstanceName, string connectionId)** | void |  |
| **SetLobSystemInstanceProperty(string lobSystemName, string lobSystemInstanceName, string propertyName, string propertyValue)** | void |  |
| **SetLobSystemProperty(string lobSystemName, string propertyName, string propertyValue)** | void |  |
## Entity Class

Namespace: Microsoft.BusinessData.MetadataModel

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **EstimatedInstanceCount** | long |  |
| **Name** | string |  |
| **Namespace** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **Entity(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Create([EntityFieldValueDictionary](#entityfieldvaluedictionary-class) fieldValues, [LobSystemInstance](#lobsysteminstance-class) lobSystemInstance)** | [EntityIdentity](#entityidentity-class) |  |
| **Execute(string methodInstanceName, [LobSystemInstance](#lobsysteminstance-class) lobSystemInstance, Object[] inputParams)** | [MethodExecutionResult](#methodexecutionresult-class) |  |
| **FindAssociated([EntityInstance](#entityinstance-class) entityInstance, string associationName, [FilterCollection](#filtercollection-class) filterList, [LobSystemInstance](#lobsysteminstance-class) lobSystemInstance)** | [EntityInstanceCollection](#entityinstancecollection-class) |  |
| **FindFiltered([FilterCollection](#filtercollection-class) filterList, string nameOfFinder, [LobSystemInstance](#lobsysteminstance-class) lobSystemInstance)** | [EntityInstanceCollection](#entityinstancecollection-class) |  |
| **FindSpecific([EntityIdentity](#entityidentity-class) identity, string specificFinderName, [LobSystemInstance](#lobsysteminstance-class) lobSystemInstance)** | [EntityInstance](#entityinstance-class) |  |
| **FindSpecificByBdcId(string bdcIdentity, string specificFinderName, [LobSystemInstance](#lobsysteminstance-class) lobSystemInstance)** | [EntityInstance](#entityinstance-class) |  |
| **FindSpecificDefault([EntityIdentity](#entityidentity-class) identity, [LobSystemInstance](#lobsysteminstance-class) lobSystemInstance)** | [EntityInstance](#entityinstance-class) |  |
| **FindSpecificDefaultByBdcId(string bdcIdentity, [LobSystemInstance](#lobsysteminstance-class) lobSystemInstance)** | [EntityInstance](#entityinstance-class) |  |
| **GetAssociationView(string associationName)** | [EntityView](#entityview-class) |  |
| **GetCreatorView(string methodInstanceName)** | [EntityView](#entityview-class) |  |
| **GetDefaultSpecificFinderView()** | [EntityView](#entityview-class) |  |
| **GetFilters(string methodInstanceName)** | [FilterCollection](#filtercollection-class) |  |
| **GetFinderView(string methodInstanceName)** | [EntityView](#entityview-class) |  |
| **GetIdentifierCount()** | ClientResult<int> |  |
| **GetIdentifiers()** | [EntityIdentifierCollection](#entityidentifiercollection-class) |  |
| **GetSpecificFinderView(string specificFinderName)** | [EntityView](#entityview-class) |  |
| **GetUpdaterView(string updaterName)** | [EntityView](#entityview-class) |  |
| **Subscribe([EntityEventType](#entityeventtype-enum) eventType, [NotificationCallback](#notificationcallback-class) notificationCallback, string onBehalfOfUser, string subscriberName, [LobSystemInstance](#lobsysteminstance-class) lobSystemInstance)** | [Subscription](#subscription-class) |  |
| **Unsubscribe([Subscription](#subscription-class) subscription, string onBehalfOfUser, string unsubscriberName, [LobSystemInstance](#lobsysteminstance-class) lobSystemInstance)** | void |  |
## EntityField Class

Namespace: Microsoft.BusinessData.MetadataModel

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ContainsLocalizedDisplayName** | bool |  |
| **DefaultDisplayName** | string |  |
| **LocalizedDisplayName** | string |  |
| **Name** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **EntityField(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## EntityFieldPropertyNames Class

Namespace: Microsoft.BusinessData.MetadataModel



### Fields

| Name | Type | Summary |
|---|---|---|
| **ContainsLocalizedDisplayName** | string |  |
| **DefaultDisplayName** | string |  |
| **LocalizedDisplayName** | string |  |
| **Name** | string |  |
## EntityIdentifier Class

Namespace: Microsoft.BusinessData.MetadataModel

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **IdentifierType** | string |  |
| **Name** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **EntityIdentifier(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **ContainsLocalizedDisplayName()** | ClientResult<bool> |  |
| **GetDefaultDisplayName()** | ClientResult<string> |  |
| **GetLocalizedDisplayName()** | ClientResult<string> |  |
## EntityIdentifierPropertyNames Class

Namespace: Microsoft.BusinessData.MetadataModel



### Fields

| Name | Type | Summary |
|---|---|---|
| **IdentifierType** | string |  |
| **Name** | string |  |
## EntityPropertyNames Class

Namespace: Microsoft.BusinessData.MetadataModel



### Fields

| Name | Type | Summary |
|---|---|---|
| **EstimatedInstanceCount** | string |  |
| **Name** | string |  |
| **Namespace** | string |  |
## EntityView Class

Namespace: Microsoft.BusinessData.MetadataModel

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Fields** | [EntityFieldCollection](#entityfieldcollection-class) |  |
| **Name** | string |  |
| **RelatedSpecificFinderName** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **EntityView(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetDefaultValues()** | [EntityFieldValueDictionary](#entityfieldvaluedictionary-class) |  |
| **GetType(string fieldDotNotation)** | ClientResult<string> |  |
| **GetTypeDescriptor(string fieldDotNotation)** | [TypeDescriptor](#typedescriptor-class) |  |
| **GetXmlSchema()** | ClientResult<string> |  |
## EntityViewObjectPropertyNames Class

Namespace: Microsoft.BusinessData.MetadataModel



### Fields

| Name | Type | Summary |
|---|---|---|
| **Fields** | string |  |
## EntityViewPropertyNames Class

Namespace: Microsoft.BusinessData.MetadataModel



### Fields

| Name | Type | Summary |
|---|---|---|
| **Name** | string |  |
| **RelatedSpecificFinderName** | string |  |
## Filter Class

Namespace: Microsoft.BusinessData.MetadataModel

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DefaultDisplayName** | string |  |
| **FilterField** | string |  |
| **FilterType** | string |  |
| **LocalizedDisplayName** | string |  |
| **Name** | string |  |
| **ValueCount** | int |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **Filter(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## FilterPropertyNames Class

Namespace: Microsoft.BusinessData.MetadataModel



### Fields

| Name | Type | Summary |
|---|---|---|
| **DefaultDisplayName** | string |  |
| **FilterField** | string |  |
| **FilterType** | string |  |
| **LocalizedDisplayName** | string |  |
| **Name** | string |  |
| **ValueCount** | string |  |
## LobSystemInstance Class

Namespace: Microsoft.BusinessData.MetadataModel

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Name** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **LobSystemInstance(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## LobSystemInstancePropertyNames Class

Namespace: Microsoft.BusinessData.MetadataModel



### Fields

| Name | Type | Summary |
|---|---|---|
| **Name** | string |  |
## MethodExecutionResult Class

Namespace: Microsoft.BusinessData.MetadataModel

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ReturnParameterCollection** | [ReturnParameterCollection](#returnparametercollection-class) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **MethodExecutionResult(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## MethodExecutionResultObjectPropertyNames Class

Namespace: Microsoft.BusinessData.MetadataModel



### Fields

| Name | Type | Summary |
|---|---|---|
| **ReturnParameterCollection** | string |  |
## ReturnParameterCollection Class

Namespace: Microsoft.BusinessData.MetadataModel

Base class: ClientObjectCollection<[EntityFieldValueDictionary](#entityfieldvaluedictionary-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [EntityFieldValueDictionary](#entityfieldvaluedictionary-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ReturnParameterCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## TypeDescriptor Class

Namespace: Microsoft.BusinessData.MetadataModel

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ContainsReadOnly** | bool |  |
| **IsCollection** | bool |  |
| **IsReadOnly** | bool |  |
| **Name** | string |  |
| **TypeName** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **TypeDescriptor(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **ContainsLocalizedDisplayName()** | ClientResult<bool> |  |
| **GetChildTypeDescriptors()** | [TypeDescriptorCollection](#typedescriptorcollection-class) |  |
| **GetDefaultDisplayName()** | ClientResult<string> |  |
| **GetLocalizedDisplayName()** | ClientResult<string> |  |
| **GetParentTypeDescriptor()** | [TypeDescriptor](#typedescriptor-class) |  |
| **IsLeaf()** | ClientResult<bool> |  |
| **IsRoot()** | ClientResult<bool> |  |
## TypeDescriptorPropertyNames Class

Namespace: Microsoft.BusinessData.MetadataModel



### Fields

| Name | Type | Summary |
|---|---|---|
| **ContainsReadOnly** | string |  |
| **IsCollection** | string |  |
| **IsReadOnly** | string |  |
| **Name** | string |  |
| **TypeName** | string |  |
## EntityFieldCollection Class

Namespace: Microsoft.BusinessData.MetadataModel.Collections

Base class: ClientObjectCollection<[EntityField](#entityfield-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [EntityField](#entityfield-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **EntityFieldCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## EntityIdentifierCollection Class

Namespace: Microsoft.BusinessData.MetadataModel.Collections

Base class: ClientObjectCollection<[EntityIdentifier](#entityidentifier-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [EntityIdentifier](#entityidentifier-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **EntityIdentifierCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## EntityInstanceCollection Class

Namespace: Microsoft.BusinessData.MetadataModel.Collections

Base class: ClientObjectCollection<[EntityInstance](#entityinstance-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [EntityInstance](#entityinstance-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **EntityInstanceCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## FilterCollection Class

Namespace: Microsoft.BusinessData.MetadataModel.Collections

Base class: ClientObjectCollection<[Filter](#filter-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [Filter](#filter-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FilterCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **SetFilterValue(string inputFilterName, int valueIndex, Object value)** | void |  |
## LobSystemInstanceCollection Class

Namespace: Microsoft.BusinessData.MetadataModel.Collections

Base class: ClientObjectCollection<[LobSystemInstance](#lobsysteminstance-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [LobSystemInstance](#lobsysteminstance-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **LobSystemInstanceCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## TypeDescriptorCollection Class

Namespace: Microsoft.BusinessData.MetadataModel.Collections

Base class: ClientObjectCollection<[TypeDescriptor](#typedescriptor-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [TypeDescriptor](#typedescriptor-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **TypeDescriptorCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## EntityEventType Enum

Namespace: Microsoft.BusinessData.Runtime



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **ItemAdded** |  |
| **ItemUpdated** |  |
| **ItemDeleted** |  |
## EntityFieldValueDictionary Class

Namespace: Microsoft.BusinessData.Runtime

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FieldValues** | Dictionary<string, Object> |  |
| **Item** | Object |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **EntityFieldValueDictionary(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **CreateCollectionInstance(string fieldDotNotation, int size)** | void |  |
| **CreateInstance(string fieldInstanceDotNotation, string fieldDotNotation)** | void |  |
| **FromXml(string xml)** | void |  |
| **GetCollectionSize(string fieldDotNotation)** | ClientResult<int> |  |
| **RefreshLoad()** | void |  |
| **ToXml()** | ClientResult<string> |  |
## EntityIdentity Class

Namespace: Microsoft.BusinessData.Runtime

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FieldValues** | Dictionary<string, Object> |  |
| **Item** | Object |  |
| **IdentifierCount** | int |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **EntityIdentity(ClientRuntimeContext context, Object[] identifierValues)** |  |
| **EntityIdentity(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **RefreshLoad()** | void |  |
## EntityIdentityPropertyNames Class

Namespace: Microsoft.BusinessData.Runtime



### Fields

| Name | Type | Summary |
|---|---|---|
| **IdentifierCount** | string |  |
## EntityInstance Class

Namespace: Microsoft.BusinessData.Runtime

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FieldValues** | Dictionary<string, Object> |  |
| **Item** | Object |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **EntityInstance(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **CreateCollectionInstance(string fieldDotNotation, int size)** | void |  |
| **CreateInstance(string fieldInstanceDotNotation, string fieldDotNotation)** | void |  |
| **DeleteObject()** | void |  |
| **FromXml(string xml)** | void |  |
| **GetIdentity()** | [EntityIdentity](#entityidentity-class) |  |
| **RefreshLoad()** | void |  |
| **ToXml()** | ClientResult<string> |  |
| **Update()** | void |  |
## NotificationCallback Class

Namespace: Microsoft.BusinessData.Runtime

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **NotificationContext** | string |  |
| **NotificationEndpoint** | string |  |
| **NotificationForwarderType** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **NotificationCallback(ClientRuntimeContext context, string notificationEndpoint)** |  |
| **NotificationCallback(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## NotificationCallbackPropertyNames Class

Namespace: Microsoft.BusinessData.Runtime



### Fields

| Name | Type | Summary |
|---|---|---|
| **NotificationContext** | string |  |
| **NotificationEndpoint** | string |  |
| **NotificationForwarderType** | string |  |
## Subscription Class

Namespace: Microsoft.BusinessData.Runtime

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Hash** | string |  |
| **ID** | IDictionary<string, Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **Subscription(ClientRuntimeContext context, ObjectPath objectPath)** |  |
| **Subscription(ClientRuntimeContext context, IDictionary<string, Object> id, string hash)** |  |
## SubscriptionPropertyNames Class

Namespace: Microsoft.BusinessData.Runtime



### Fields

| Name | Type | Summary |
|---|---|---|
| **Hash** | string |  |
| **ID** | string |  |
## SPActivityResponseStatus Enum

Namespace: Microsoft.SharePoint.Activities



### Values

| Name | Summary |
|---|---|
| **Success** |  |
| **UnknownError** |  |
| **BadRequest** |  |
| **AccessDenied** |  |
| **ActivityNotFound** |  |
| **ActivityAlreadyExists** |  |
| **Disabled** |  |
| **InternalError** |  |
## AtoScenario Enum

Namespace: Microsoft.SharePoint.AddToOneDrive



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Vault** |  |
| **AlbumPhoto** |  |
| **UrlFile** |  |
## AppSource Enum

Namespace: Microsoft.SharePoint.Administration



### Values

| Name | Summary |
|---|---|
| **InvalidSource** |  |
| **Marketplace** |  |
| **CorporateCatalog** |  |
| **DeveloperSite** |  |
| **ObjectModel** |  |
| **RemoteObjectModel** |  |
| **SiteCollectionCorporateCatalog** |  |
## BrandingProfileType Enum

Namespace: Microsoft.SharePoint.Administration



### Values

| Name | Summary |
|---|---|
| **Primary** |  |
| **Secondary** |  |
## CustomFontsResource Class

Namespace: Microsoft.SharePoint.Administration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **byteArray** | byte[] |  |
| **fileName** | string |  |
| **fullPath** | string |  |
| **MajVer** | int |  |
| **type** | [CustomFontsResourceType](#customfontsresourcetype-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CustomFontsResourceType Enum

Namespace: Microsoft.SharePoint.Administration



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Catalog** |  |
| **Font** |  |
## DesignPackageType Enum

Namespace: Microsoft.SharePoint.Administration



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Topic** |  |
| **Showcase** |  |
| **Blank** |  |
| **TeamSite** |  |
## FileRequestBrandingAssetConfig Class

Namespace: Microsoft.SharePoint.Administration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AssetLibraryRelativeUrl** | string |  |
| **AssetLibraryUrl** | string |  |
| **BrandedProfiles** | IList<[FileRequestBrandingProfile](#filerequestbrandingprofile-class)> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FileRequestBrandingCdnInfo Class

Namespace: Microsoft.SharePoint.Administration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **BackgroundFilePublicCdnUrl** | string |  |
| **LogoFilePublicCdnUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FileRequestBrandingProfile Class

Namespace: Microsoft.SharePoint.Administration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **BackgroundFileId** | Guid |  |
| **BackgroundFileName** | string |  |
| **BackgroundFileUrl** | string |  |
| **LogoFileId** | Guid |  |
| **LogoFileName** | string |  |
| **LogoFileUrl** | string |  |
| **ProfileType** | [BrandingProfileType](#brandingprofiletype-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## MnAApiCaller Enum

Namespace: Microsoft.SharePoint.Administration



### Values

| Name | Summary |
|---|---|
| **LocalCall** |  |
| **Joblet** |  |
| **Taps** |  |
| **Symphony** |  |
| **Monetization** |  |
## MnATapsStatusDetails Class

Namespace: Microsoft.SharePoint.Administration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **SiteMoveJobJson** | string |  |
| **StatusCode** | [MnAStatusCode](#mnastatuscode-enum) |  |
| **StatusDetails** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## OrgAssetFlags Enum

Namespace: Microsoft.SharePoint.Administration



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **CopilotSearchable** |  |
## OrgAssets Class

Namespace: Microsoft.SharePoint.Administration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CentralAssetRepositoryLibraries** | [OrgAssetsLibraryCollection](#orgassetslibrarycollection-class) |  |
| **Domain** | [ResourcePath](#resourcepath-class) |  |
| **OrgAssetsLibraries** | [OrgAssetsLibraryCollection](#orgassetslibrarycollection-class) |  |
| **SiteId** | Guid |  |
| **Url** | [ResourcePath](#resourcepath-class) |  |
| **WebId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## OrgAssetsLibrary Class

Namespace: Microsoft.SharePoint.Administration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DisplayName** | string |  |
| **FileType** | string |  |
| **LibraryUrl** | [ResourcePath](#resourcepath-class) |  |
| **ListId** | Guid |  |
| **OrgAssetFlags** | [OrgAssetFlags](#orgassetflags-enum) |  |
| **OrgAssetType** | [OrgAssetType](#orgassettype-enum) |  |
| **ThumbnailUrl** | [ResourcePath](#resourcepath-class) |  |
| **UniqueId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## OrgAssetsLibraryCollection Class

Namespace: Microsoft.SharePoint.Administration

Base class: ClientValueObjectCollection<[OrgAssetsLibrary](#orgassetslibrary-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **OrgAssetsLibraries** | IList<[OrgAssetsLibrary](#orgassetslibrary-class)> |  |
| **TypeId** | string |  |
| **ChildItemsName** | string |  |
| **Count** | int |  |
| **Item** | [OrgAssetsLibrary](#orgassetslibrary-class) |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## OrgAssetType Enum

Namespace: Microsoft.SharePoint.Administration



### Values

| Name | Summary |
|---|---|
| **Undefined** |  |
| **ImageDocumentLibrary** |  |
| **OfficeTemplateLibrary** |  |
| **OfficeFontLibrary** |  |
| **BrandFontsLibrary** |  |
| **BrandKitLibrary** |  |
| **BrandColorsList** |  |
| **OrgSkillsLibrary** |  |
## SPEnterpriseContentTypeSyncTrigger Enum

Namespace: Microsoft.SharePoint.Administration



### Values

| Name | Summary |
|---|---|
| **UserTriggeredForRefresh** |  |
| **RefreshECTsOnSiteRestore** |  |
| **RefreshStaleContentType** |  |
| **AddCopyContentTypeAsync** |  |
| **BackfillContentTypesUsage** |  |
## SPResilienceModeType Enum

Namespace: Microsoft.SharePoint.Administration



### Values

| Name | Summary |
|---|---|
| **DefaultAAD** |  |
| **Enabled** |  |
| **Disabled** |  |
## TenantApplyFileVersionPolicyRequestAction Enum

Namespace: Microsoft.SharePoint.Administration



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **SetVersionPolicy** |  |
| **TrimVersions** |  |
| **CollectVersionData** |  |
## UnlicensedOdbLicenseEnforcementWarningContext Class

Namespace: Microsoft.SharePoint.Administration.OdbLicenseEnforcement

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **GeneratedOn** | DateTime |  |
| **WarningStatus** | [UnlicensedOdbWarningStatus](#unlicensedodbwarningstatus-enum) |  |
| **WarningStatusEffectiveUntil** | DateTime |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## UnlicensedOdbWarningStatus Enum

Namespace: Microsoft.SharePoint.Administration.OdbLicenseEnforcement



### Values

| Name | Summary |
|---|---|
| **ToBeMarkedReadOnly** |  |
| **ToBeArchived** |  |
| **Archived** |  |
## SemanticSearchCrawlerEnqueueItem Class

Namespace: Microsoft.SharePoint.Administration.SemanticSearchCrawler

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AssociateSiteId** | Guid |  |
| **ItemId** | int |  |
| **ItemUniqueId** | Guid |  |
| **ItemUrl** | string |  |
| **ListId** | Guid |  |
| **SecondsInDB** | int |  |
| **SemanticSearchServiceEndPointJson** | string |  |
| **SourceAction** | int |  |
| **VroomId** | string |  |
| **WorkItemId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SystemSiteLockExpirationResult Class

Namespace: Microsoft.SharePoint.Administration.SiteMove.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DatabaseNowUtc** | DateTime |  |
| **Error** | int |  |
| **ExistingExpirationUtc** | DateTime |  |
| **ExistingFirstAcquiredUtc** | DateTime |  |
| **ExistingLockRequestor** | string |  |
| **Expiration** | DateTime |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RestrictedSiteCreationMode Enum

Namespace: Microsoft.SharePoint.Administration.SPOnlineProvisioning



### Values

| Name | Summary |
|---|---|
| **Deny** |  |
| **Allow** |  |
## RestrictedSiteCreationSiteType Enum

Namespace: Microsoft.SharePoint.Administration.SPOnlineProvisioning



### Values

| Name | Summary |
|---|---|
| **All** |  |
| **SharePoint** |  |
| **OneDrive** |  |
| **Team** |  |
| **Communication** |  |
## AttestationPolicyResourceStorage Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: [PolicyResourceStorage](#policyresourcestorage-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **TypeId** | string |  |
| **createdOn** | DateTime |  |
| **lastScopedOn** | DateTime |  |
| **lookupSiteId** | [FieldLookupValue](#fieldlookupvalue-class) |  |
| **notificationData** | string |  |
| **notificationStatus** | [PolicyNotificationStatus](#policynotificationstatus-enum) |  |
| **policyActionLog** | string |  |
| **resourceId** | Guid |  |
| **resourceState** | [PolicyResourceState](#policyresourcestate-enum) |  |
| **resourceStateTransitionData** | string |  |
| **resourceType** | [PolicyResourceType](#policyresourcetype-enum) |  |
| **updatedOn** | DateTime |  |
| **userResponses** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AuditData Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ClientIP** | string |  |
| **CorrelationId** | Guid |  |
| **CreationTime** | DateTime |  |
| **EventData** | string |  |
| **EventDataParsed** | [EventData](#eventdata-class) |  |
| **EventSource** | string |  |
| **Id** | string |  |
| **ItemType** | string |  |
| **ListItemUniqueId** | Guid |  |
| **ModifiedProperties** | IList<[ModifiedProperty](#modifiedproperty-class)> |  |
| **Name** | string |  |
| **NewValue** | string |  |
| **ObjectId** | string |  |
| **OldValue** | string |  |
| **Parameters** | IList<[Parameter](#parameter-class)> |  |
| **Site** | string |  |
| **Target** | IList<[TargetProperty](#targetproperty-class)> |  |
| **TargetUserOrGroupName** | string |  |
| **TargetUserOrGroupType** | string |  |
| **TeamName** | string |  |
| **UserId** | string |  |
| **UserType** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AuditJobStatus Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Queued** |  |
| **Active** |  |
| **Succeeded** |  |
| **PermanentFailed** |  |
| **TransientFailed** |  |
| **TimedOut** |  |
| **Cancelled** |  |
| **Cancelling** |  |
| **Deleted** |  |
## AuditSearchRequestStatus Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CompletedTimeUtc** | DateTime |  |
| **CompletenessPercent** | float |  |
| **CorrelationId** | Guid |  |
| **CreatedTimeUtc** | DateTime |  |
| **DataGroupId** | string |  |
| **ErrorMessage** | string |  |
| **ExecutedTimeUtc** | DateTime |  |
| **JobId** | string |  |
| **LastModifiedTimeUtc** | DateTime |  |
| **ProgressPercent** | float |  |
| **Request** | string |  |
| **RequestId** | string |  |
| **RequestStorageName** | string |  |
| **ResultStorageName** | string |  |
| **SearchUser** | string |  |
| **Status** | [AuditJobStatus](#auditjobstatus-enum) |  |
| **Throttled** | bool |  |
| **TotalItemCount** | long |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AuthoritativeResourceProperties Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **IsAuthoritativeSetBy** | string |  |
| **IsAuthoritativeSetByUpn** | string |  |
| **IsAuthoritativeSetByUserId** | string |  |
| **IsAuthoritativeSetDate** | DateTime |  |
| **SiteId** | Guid |  |
| **SiteTitle** | string |  |
| **SiteUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## BulkInsertOperationResult Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AuthoritativeResourceProperties** | [AuthoritativeResourceProperties](#authoritativeresourceproperties-class) |  |
| **ErrorMessage** | string |  |
| **IsSuccess** | bool |  |
| **SiteId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ChangeHistoryReportType Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **SiteSettings** |  |
| **TenantSettings** |  |
## ContentEventActivityProcessedStatus Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **UnProcessed** |  |
| **Processed** |  |
| **Failed** |  |
## ContentEventCategory Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Ransomware** |  |
| **HighVolumeDownload** |  |
| **HighVolumeDelete** |  |
| **HighVolumeShare** |  |
| **MassDeletion** |  |
## ContentManagementAssessmentOperationResult Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **dataAccessGovernanceErrorMessage** | string |  |
| **siteLifecycleManagementErrorMessage** | string |  |
| **siteLifecycleManagementPolicyResultState** | [ResultState](#resultstate-enum) |  |
| **sitePermissionsReportResultState** | [ResultState](#resultstate-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ContentManagementAssessmentPolicyReportDetails Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **totalImpactedSites** | int |  |
| **totalInactiveSites** | int |  |
| **totalOwnerlessSites** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ContentManagementAssessmentResults Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **isEligible** | bool |  |
| **lastUpdatedTime** | DateTime |  |
| **requestedTime** | DateTime |  |
| **siteLifecycleManagementImpactedFileUrl** | string |  |
| **siteLifecycleManagementPolicyExecutionId** | int |  |
| **siteLifecycleManagementPolicyId** | Guid |  |
| **siteLifecycleManagementPolicyLastUpdatedTime** | DateTime |  |
| **siteLifecycleManagementPolicyResultState** | [ResultState](#resultstate-enum) |  |
| **siteLifecycleManagementReportDetails** | [ContentManagementAssessmentPolicyReportDetails](#contentmanagementassessmentpolicyreportdetails-class) |  |
| **sitePermissionsReportDefinitionId** | string |  |
| **sitePermissionsReportDetails** | [SitePermissionsReportDetails](#sitepermissionsreportdetails-class) |  |
| **sitePermissionsReportId** | string |  |
| **sitePermissionsReportLastUpdatedTime** | DateTime |  |
| **sitePermissionsReportQueuedTime** | DateTime |  |
| **sitePermissionsReportResultState** | [ResultState](#resultstate-enum) |  |
| **totalCountOfSitesInTenant** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## EventData Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ArchiveUrl** | string |  |
| **Group** | string |  |
| **HubSiteId** | Guid |  |
| **Identity** | string |  |
| **IsHubSite** | string |  |
| **NewSiteUrl** | string |  |
| **PreviousHubSiteId** | Guid |  |
| **SourceSiteUrl** | string |  |
| **StorageMaximumLevel** | long |  |
| **StoragePreviousMaximumLevel** | long |  |
| **StoragePreviousWarningLevel** | long |  |
| **StorageWarningLevel** | long |  |
| **TargetSiteUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## GovernanceHub Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **executionIdentifiers** | string |  |
| **lastActionedOn** | DateTime |  |
| **lastEmailSentOn** | DateTime |  |
| **lastVisitedOn** | DateTime |  |
| **resourceDetails** | string |  |
| **updatedOn** | DateTime |  |
| **userId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## GroupSitesActivityDetail Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **GroupId** | Guid |  |
| **LastActivityDate** | DateTime |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## IHighVolumeComponent Interface

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



## ImpactedAsset Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## InactiveSitePolicyResourceState Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Active** |  |
| **Notified1** |  |
| **Notified2** |  |
| **Notified3** |  |
| **Locked** |  |
| **Deleted** |  |
| **Unactioned** |  |
| **AlreadyActioned** |  |
## InactiveSitePolicyResourceStorage Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **createdOn** | DateTime |  |
| **lastScopedOn** | DateTime |  |
| **lastTransitionedOn** | DateTime |  |
| **lookupSiteId** | [FieldLookupValue](#fieldlookupvalue-class) |  |
| **notificationData** | string |  |
| **notificationStatus** | [PolicyNotificationStatus](#policynotificationstatus-enum) |  |
| **resourceId** | Guid |  |
| **resourceState** | [PolicyResourceState](#policyresourcestate-enum) |  |
| **resourceStateTransitionData** | string |  |
| **resourceType** | [PolicyResourceType](#policyresourcetype-enum) |  |
| **updatedOn** | DateTime |  |
| **userResponses** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## InactiveSitePolicyResourceStorageColumnName Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **ResourceId** |  |
| **ResourceType** |  |
| **ResourceState** |  |
| **LastScopedOn** |  |
| **CreatedOn** |  |
| **UpdatedOn** |  |
| **LookupSiteId** |  |
| **ResourceStateTransitionData** |  |
| **NotificationData** |  |
| **NotificationStatus** |  |
| **UserResponses** |  |
## InactiveSitePolicyResourceType Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Site** |  |
## InsightsQueueItem Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **insightsCompletionTime** | DateTime |  |
| **insightsScenario** | [SharePointAdvancedManagementFeature](#sharepointadvancedmanagementfeature-enum) |  |
| **itemId** | int |  |
| **reportCreationTime** | DateTime |  |
| **reportDataFileName** | string |  |
| **reportId** | string |  |
| **status** | [InsightsQueueItemStatus](#insightsqueueitemstatus-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## InsightsQueueItemStatus Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Created** |  |
| **InProgress** |  |
| **Completed** |  |
| **Failed** |  |
| **Expired** |  |
| **Deleted** |  |
## InsightsSummaryResponse Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **insightsSummary** | string |  |
| **totalPagedCount** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ModifiedProperty Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Name** | string |  |
| **NewValue** | string |  |
| **OldValue** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## OdbProvisioningStatus Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **NotProvisioned** |  |
| **Pending** |  |
| **Provisioned** |  |
| **Blocked** |  |
| **UserNotFound** |  |
| **NotLocalRegion** |  |
| **NotEnabled** |  |
| **NotLocalFarm** |  |
## OwnershipPolicyResourceStorage Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **createdOn** | DateTime |  |
| **lastScopedOn** | DateTime |  |
| **lookupSiteId** | [FieldLookupValue](#fieldlookupvalue-class) |  |
| **notificationData** | string |  |
| **notificationStatus** | [PolicyNotificationStatus](#policynotificationstatus-enum) |  |
| **policyActionLog** | string |  |
| **resourceId** | Guid |  |
| **resourceState** | [PolicyResourceState](#policyresourcestate-enum) |  |
| **resourceStateTransitionData** | string |  |
| **resourceType** | [PolicyResourceType](#policyresourcetype-enum) |  |
| **updatedOn** | DateTime |  |
| **userResponses** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## OwnershipPolicyResourceStorageColumnName Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **ResourceId** |  |
| **ResourceType** |  |
| **ResourceState** |  |
| **LastScopedOn** |  |
| **CreatedOn** |  |
| **UpdatedOn** |  |
| **LookupSiteId** |  |
| **ResourceStateTransitionData** |  |
| **NotificationStatus** |  |
| **NotificationData** |  |
| **PolicyActionLog** |  |
| **UserResponses** |  |
## PageResponse Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ContinuationToken** | string |  |
| **PageNumber** | int |  |
| **PageResult** | IEnumerable<[AuditSearchRequestStatus](#auditsearchrequeststatus-class)> |  |
| **PageSize** | int |  |
| **TotalCount** | int |  |
| **TotalPages** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## Parameter Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## PolicyAutomationTask Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **ChildStart** |  |
| **ParentScope** |  |
| **ChildScope** |  |
| **Action** |  |
| **WorkFlowStart** |  |
| **WorkFlowEnd** |  |
| **WorkFlowSuspend** |  |
| **OdbReadiness** |  |
| **OdbUserReadiness** |  |
## PolicyDefinitionColumn Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **CreatedBy** |  |
| **CreatedTime** |  |
| **LastUpdatedTime** |  |
| **PolicyCustomName** |  |
| **PolicyDefinitionDetails** |  |
| **PolicyDeleteReason** |  |
| **PolicyDescription** |  |
| **PolicyFrequencyUnit** |  |
| **PolicyFrequencyValue** |  |
| **PolicyId** |  |
| **PolicyState** |  |
| **PolicyTags** |  |
| **PolicyTemplate** |  |
| **PolicyType** |  |
| **PolicyVersion** |  |
| **UpdatedBy** |  |
## PolicyDefinitionState Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Enabled** |  |
| **Disabled** |  |
| **Deleted** |  |
## PolicyExecutionStatus Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Scheduled** |  |
| **Running** |  |
| **Success** |  |
| **Failure** |  |
| **Abandoned** |  |
| **Created** |  |
## PolicyFrequencyUnits Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Daily** |  |
| **Weekly** |  |
| **Monthly** |  |
## PolicyNotificationStatus Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Notified** |  |
| **Responded** |  |
| **Unattended** |  |
| **Unnotified** |  |
## PolicyReportHeader Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Action** |  |
| **ActionStatus** |  |
| **ActionStatusOfPolicy** |  |
| **ActiveSiteMemberUserInfoList** |  |
| **DateCreated** |  |
| **DaysSinceFirstNotification** |  |
| **EnforcedOn** |  |
| **FirstScopedOn** |  |
| **IsSiteInactive** |  |
| **IsSiteOwnerless** |  |
| **IsSiteRetained** |  |
| **IsTeamsConnected** |  |
| **LastAttestationDate** |  |
| **LastAttestedBy** |  |
| **LastSiteActivityOn** |  |
| **ManagerOfPreviousOwnerUserInfoList** |  |
| **MinimumOwnerCount** |  |
| **NextSiteLifeCycleStatus** |  |
| **NotifiedActiveSiteMemberEmailList** |  |
| **NotifiedManagerOfPreviousOwnerEmailList** |  |
| **NotifiedSiteAdminEmailList** |  |
| **NotifiedSiteOwnerEmailList** |  |
| **PolicyNotificationStatus** |  |
| **ReadOnlyDuration** |  |
| **ReportDate** |  |
| **SensitivityLabel** |  |
| **SiteAdminCount** |  |
| **SiteAdminEmailList** |  |
| **SiteLockState** |  |
| **SiteOwnerCount** |  |
| **SiteOwnerEmailList** |  |
| **StorageUsed** |  |
| **Template** |  |
| **Title** |  |
| **TotalNotificationCount** |  |
| **Url** |  |
| **SiteId** |  |
| **LastNotifiedOn** |  |
## PolicyResourceState Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Archived** |  |
| **Deleted** |  |
| **ReadOnlyLocked** |  |
| **Unactioned** |  |
| **AlreadyActioned** |  |
| **Active** |  |
## PolicyResourceStorage Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **createdOn** | DateTime |  |
| **lastScopedOn** | DateTime |  |
| **lookupSiteId** | [FieldLookupValue](#fieldlookupvalue-class) |  |
| **notificationData** | string |  |
| **notificationStatus** | [PolicyNotificationStatus](#policynotificationstatus-enum) |  |
| **policyActionLog** | string |  |
| **resourceId** | Guid |  |
| **resourceState** | [PolicyResourceState](#policyresourcestate-enum) |  |
| **resourceStateTransitionData** | string |  |
| **resourceType** | [PolicyResourceType](#policyresourcetype-enum) |  |
| **updatedOn** | DateTime |  |
| **userResponses** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## PolicyResourceStorageColumnName Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **ResourceId** |  |
| **ResourceType** |  |
| **ResourceState** |  |
| **LastScopedOn** |  |
| **CreatedOn** |  |
| **UpdatedOn** |  |
| **LookupSiteId** |  |
| **ResourceStateTransitionData** |  |
| **NotificationStatus** |  |
| **NotificationData** |  |
| **PolicyActionLog** |  |
| **UserResponses** |  |
## PolicyResourceType Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Site** |  |
## PolicyTagValue Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **ModifyExecutionFrequency** |  |
## PolicyTemplate Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **InactivePolicy** |  |
| **OwnershipPolicy** |  |
| **AttestationPolicy** |  |
| **ContentManagementAssessmentPolicy** |  |
## PolicyTypes Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Custom** |  |
| **Internal** |  |
## PolicyWorkItemType Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Parent** |  |
| **Child** |  |
## RansomwareActivityColumn Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **ActivityId** |  |
| **ActivityGeneratedOn** |  |
| **AssignedTo** |  |
| **Category** |  |
| **Classification** |  |
| **CreatedTime** |  |
| **DetectionSource** |  |
| **DriveId** |  |
| **EventId** |  |
| **FirstActivity** |  |
| **ImpactedAssetLocation** |  |
| **ImpactedAssets** |  |
| **ImpactedAssetsCount** |  |
| **ImpactedAssetsUserCount** |  |
| **ImpactedDocLibName** |  |
| **InvestigationState** |  |
| **LastActivity** |  |
| **LastUpdatedTime** |  |
| **RansomwareDetectionReason** |  |
| **RansomwareDetectionScore** |  |
| **RunId** |  |
| **SiteId** |  |
| **SiteOwner** |  |
| **SiteType** |  |
| **SiteName** |  |
| **SiteUrl** |  |
| **Status** |  |
| **SyncStatus** |  |
| **TagId** |  |
| **UpdatedBy** |  |
| **UserName** |  |
| **WebId** |  |
## RansomwareActivitySiteType Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **OneDrive** |  |
| **SharePoint** |  |
## RansomwareActivityStatus Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Open** |  |
| **Active** |  |
| **InProgress** |  |
| **Resolved** |  |
| **ResolvedByEvent** |  |
## RansomwareActivitySyncStatus Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Paused** |  |
| **Resynced** |  |
## RansomwareClassification Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **TruePositiveRansomwareConfirmed** |  |
| **BenignPositive** |  |
| **FalsePositive** |  |
| **Undetermined** |  |
## RansomwareEventColumn Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **AssignedTo** |  |
| **Category** |  |
| **Classification** |  |
| **ConsolidatedReportLocation** |  |
| **CreatedTime** |  |
| **Determination** |  |
| **EventId** |  |
| **FirstOccurrence** |  |
| **LastUpdatedTime** |  |
| **LastOccurrence** |  |
| **InvestigationState** |  |
| **Severity** |  |
| **Status** |  |
| **TagId** |  |
| **TotalHighVolumeComponentActivityDetectionCount** |  |
| **UpdatedBy** |  |
## RansomwareEventSiteRestorePointsColumn Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **SiteId** |  |
| **RansomwareEventId** |  |
| **RestorePointId** |  |
| **RestorePointTimeUtc** |  |
| **RestorePointType** |  |
| **RestorePointStatus** |  |
| **SiteUrl** |  |
## RansomwareEventStatus Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **CollectingData** |  |
| **Open** |  |
| **Active** |  |
| **InProgress** |  |
| **Resolved** |  |
## RansomwareInvestigationState Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **NotStarted** |  |
| **Restored** |  |
| **Started** |  |
## RansomwareProperties Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **activityGeneratedOn** | DateTime |  |
| **activityId** | Guid |  |
| **category** | [ContentEventCategory](#contenteventcategory-enum) |  |
| **detectionSource** | string |  |
| **driveId** | string |  |
| **firstActivity** | DateTime |  |
| **impactedAssetLocation** | string |  |
| **impactedAssetsCount** | int |  |
| **impactedDocLibName** | string |  |
| **impactedSiteType** | [RansomwareActivitySiteType](#ransomwareactivitysitetype-enum) |  |
| **lastActivity** | DateTime |  |
| **processedStatus** | [ContentEventActivityProcessedStatus](#contenteventactivityprocessedstatus-enum) |  |
| **ransomwareDetectionReason** | string |  |
| **ransomwareDetectionScore** | double |  |
| **runId** | Guid |  |
| **siteLabelId** | string |  |
| **siteLabelName** | string |  |
| **siteName** | string |  |
| **siteOwnerName** | string |  |
| **siteSubscriptionId** | Guid |  |
| **siteUrl** | string |  |
| **userName** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RansomwareReportNameType Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **ContentEventsRansomwareReport** |  |
## RansomwareSeverity Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **High** |  |
| **Low** |  |
| **Medium** |  |
## RansomwareSiteRestoreStatus Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Unavailable** |  |
| **InProgress** |  |
| **Complete** |  |
## RecentAdminActionReport Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **actions** | string |  |
| **createdByEmail** | string |  |
| **createdByName** | string |  |
| **createdDate** | DateTime |  |
| **downloadLink** | string |  |
| **name** | string |  |
| **numberOfRecords** | long |  |
| **progressPercentage** | double |  |
| **queryEndDate** | DateTime |  |
| **queryStartDate** | DateTime |  |
| **reportType** | [ChangeHistoryReportType](#changehistoryreporttype-enum) |  |
| **requestId** | Guid |  |
| **sites** | string |  |
| **sPOCorrelationId** | Guid |  |
| **status** | [RecentAdminActionReportStatus](#recentadminactionreportstatus-enum) |  |
| **uALCorrelationId** | Guid |  |
| **uALNumberOfRecords** | long |  |
| **users** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RecentAdminActionReportStatus Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Cancelled** |  |
| **Completed** |  |
| **Created** |  |
| **Failed** |  |
| **InProgress** |  |
| **PreparingForDownload** |  |
| **Queued** |  |
## RestrictedSearchStage Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Disabled** |  |
| **Enabled** |  |
## ResultState Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Requested** |  |
| **AwaitingResults** |  |
| **Failed** |  |
| **Completed** |  |
| **Disabled** |  |
| **TimedOut** |  |
## SharePointAdvancedManagementFeature Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **ChangeHistorySiteSettingsReport** |  |
| **ChangeHistoryTenantSettingsReport** |  |
| **ContentManagementAssessmentPolicyReport** |  |
| **DataAccessGovernanceAnyoneSharingReport** |  |
| **DataAccessGovernanceExternalSharingReport** |  |
| **DataAccessGovernanceInternalSharingReport** |  |
| **DataAccessGovernanceEveryoneExceptExternalUsersMembership** |  |
| **DataAccessGovernanceSensitivityLabels** |  |
| **DataAccessGovernanceEveryoneExceptExternalUsersContent** |  |
| **DataAccessGovernancePermissionedUsers** |  |
| **InactiveSitesPolicyReport** |  |
| **OwnershipManagementPolicyReport** |  |
## SitePermissionsReportDetails Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **anyoneLinksSiteCount** | int |  |
| **eeeuPermissionSiteCount** | int |  |
| **reportTotalSiteCount** | int |  |
| **uniquePermissionSiteCount** | int |  |
| **uniqueSiteCount** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPContentEventsCustomEmailProperty Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Category** | [ContentEventCategory](#contenteventcategory-enum) |  |
| **EmailAddresses** | IList<string> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TargetProperty Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TeamsSitesActivityDetail Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **LastActivityDate** | DateTime |  |
| **TeamId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TenantAdminActionSource Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **AzureActiveDirectory** |  |
| **ExchangeAdminCenter** |  |
| **Microsoft365AdminCenter** |  |
| **SecurityAndComplianceAdminCenter** |  |
| **SharePointAdminCenter** |  |
| **SharePointOnlineManagementShell** |  |
| **TeamsAdminCenter** |  |
## TenantAdminActionStatus Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Failed** |  |
| **InProgress** |  |
| **PartialSuccess** |  |
| **Success** |  |
| **Timeout** |  |
## TenantAdminActionType Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **ClassicSiteCreation** |  |
| **HubSiteAssociation** |  |
| **ModernSiteCreation** |  |
| **RootSiteRestore** |  |
| **SitePurgeDeletion** |  |
| **SiteRestore** |  |
| **SiteSoftDeletion** |  |
| **SwappingSite** |  |
| **UpdateAdmins** |  |
| **UpdateGroupUsers** |  |
| **UpdateHubSettings** |  |
| **UpdateIBMode** |  |
| **UpdateIBSegments** |  |
| **UpdatePrimaryAdmin** |  |
| **UpdateSecondaryAdmins** |  |
| **UpdateSiteAddress** |  |
| **UpdateSiteSensitivity** |  |
| **UpdateSiteSharing** |  |
| **UpdateSiteStorage** |  |
| **UpdateSiteTitle** |  |
| **UpdateSiteUserGroups** |  |
| **RegisterHubSite** |  |
| **UnregisterHubSite** |  |
| **UpdateGroupOwners** |  |
| **UpdateGroupMembers** |  |
| **UpdateSiteAdmins** |  |
| **UpdateSiteOwners** |  |
| **UpdateSiteMembers** |  |
| **UpdateSiteVisitors** |  |
| **UpdateTeamDetails** |  |
| **UpdateGroupDetails** |  |
| **UpdateGroupSettings** |  |
| **UpdateTeamsSettings** |  |
| **UpdateExchangeSettings** |  |
| **UpdateGroupEmail** |  |
| **UpdateTeamEmail** |  |
| **AddTeamToGroup** |  |
| **ArchiveSite** |  |
| **UnarchiveSite** |  |
| **ArchivedSiteSoftDeletion** |  |
| **ArchivedSiteRestore** |  |
| **UpdateTeamMembers** |  |
| **UpdateTeamOwners** |  |
| **SoftUnarchiveSite** |  |
| **UpdateRestrictedAccessSiteSetting** |  |
| **UpdateCustomScriptsSetting** |  |
## TenantAdminListItemColumnValue Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **columnName** | string |  |
| **columnValue** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TenantAdminPolicyDefinition Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **createdBy** | string |  |
| **lastUpdatedTime** | DateTime |  |
| **policyCreatedTime** | DateTime |  |
| **policyCustomName** | string |  |
| **policyDefinitionDetails** | string |  |
| **policyDeleteReason** | string |  |
| **policyDescription** | string |  |
| **policyFrequencyUnit** | [PolicyFrequencyUnits](#policyfrequencyunits-enum) |  |
| **policyFrequencyValue** | int |  |
| **policyId** | Guid |  |
| **policyState** | [PolicyDefinitionState](#policydefinitionstate-enum) |  |
| **policyTags** | string |  |
| **policyTemplate** | [PolicyTemplate](#policytemplate-enum) |  |
| **policyType** | [PolicyTypes](#policytypes-enum) |  |
| **policyVersion** | int |  |
| **updatedBy** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TenantAdminPolicyReport Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **policyExecutionTime** | DateTime |  |
| **policyExecutionId** | int |  |
| **policyId** | Guid |  |
| **policyReportDetails** | string |  |
| **policyVersion** | int |  |
| **reportCreationTime** | DateTime |  |
| **reportUpdationTime** | DateTime |  |
| **usersToExclude** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TenantAdminRansomwareActivitiesOverview Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **categoryThresholdLimit** | int |  |
| **firstActivityTime** | DateTime |  |
| **impactedAssetsCount** | int |  |
| **lastActivityTime** | DateTime |  |
| **oneDriveActivityCount** | int |  |
| **restorePointIntegrationEnabled** | bool |  |
| **sharePointActivityCount** | int |  |
| **totalActivitiesCount** | int |  |
| **totalHighVolumeComponentActivityDetectionCount** | int |  |
| **unresolvedActivitiesCount** | int |  |
| **usersCount** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TenantAdminRansomwareActivity Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **activityGeneratedOn** | DateTime |  |
| **activityId** | Guid |  |
| **assignedTo** | string |  |
| **category** | [ContentEventCategory](#contenteventcategory-enum) |  |
| **classification** | [RansomwareClassification](#ransomwareclassification-enum) |  |
| **createdTime** | DateTime |  |
| **detectionSource** | string |  |
| **driveId** | string |  |
| **eventId** | Guid |  |
| **firstActivity** | DateTime |  |
| **impactedAssetLocation** | string |  |
| **impactedAssets** | string |  |
| **impactedAssetsCount** | int |  |
| **impactedAssetsUserCount** | int |  |
| **impactedDocLibName** | string |  |
| **investigationState** | [RansomwareInvestigationState](#ransomwareinvestigationstate-enum) |  |
| **lastActivity** | DateTime |  |
| **lastUpdatedTime** | DateTime |  |
| **processedStatus** | [ContentEventActivityProcessedStatus](#contenteventactivityprocessedstatus-enum) |  |
| **ransomwareDetectionReason** | string |  |
| **RansomwareDetectionScore** | double |  |
| **runId** | Guid |  |
| **siteId** | Guid |  |
| **siteName** | string |  |
| **siteOwner** | string |  |
| **siteType** | [RansomwareActivitySiteType](#ransomwareactivitysitetype-enum) |  |
| **siteUrl** | string |  |
| **status** | [RansomwareActivityStatus](#ransomwareactivitystatus-enum) |  |
| **syncStatus** | [RansomwareActivitySyncStatus](#ransomwareactivitysyncstatus-enum) |  |
| **tagId** | string |  |
| **updatedBy** | string |  |
| **userName** | string |  |
| **webId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TenantAdminRansomwareEvent Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **assignedTo** | string |  |
| **category** | [ContentEventCategory](#contenteventcategory-enum) |  |
| **categoryThresholdLimit** | int |  |
| **classification** | [RansomwareClassification](#ransomwareclassification-enum) |  |
| **consolidatedReportLocation** | string |  |
| **createdTime** | DateTime |  |
| **eventId** | Guid |  |
| **firstOccurrence** | DateTime |  |
| **investigationState** | [RansomwareInvestigationState](#ransomwareinvestigationstate-enum) |  |
| **lastOccurrence** | DateTime |  |
| **lastUpdatedTime** | DateTime |  |
| **severity** | [RansomwareSeverity](#ransomwareseverity-enum) |  |
| **status** | [RansomwareEventStatus](#ransomwareeventstatus-enum) |  |
| **tagId** | string |  |
| **totalHighVolumeComponentActivityDetectionCount** | int |  |
| **updatedBy** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TenantAdminRansomwareEventSiteRestorePoint Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ransomwareEventId** | Guid |  |
| **restorePointId** | Guid |  |
| **restorePointState** | [RansomwareSiteRestoreStatus](#ransomwaresiterestorestatus-enum) |  |
| **restorePointTimeUtc** | DateTime |  |
| **restorePointType** | string |  |
| **siteId** | Guid |  |
| **siteUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TenantAdminRansomwareEventsOverview Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **activeEventsCount** | int |  |
| **openEventsCount** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TenantAdminRecentAction Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **adminActionId** | string |  |
| **adminActionSource** | [TenantAdminActionSource](#tenantadminactionsource-enum) |  |
| **adminActionStatus** | [TenantAdminActionStatus](#tenantadminactionstatus-enum) |  |
| **adminActionType** | [TenantAdminActionType](#tenantadminactiontype-enum) |  |
| **correlationId** | Guid |  |
| **createdTime** | DateTime |  |
| **isPartOfBulkUpdate** | bool |  |
| **key** | string |  |
| **name** | string |  |
| **newValue** | string |  |
| **oldValue** | string |  |
| **type** | string |  |
| **url** | string |  |
| **userEmail** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TenantAdminRecentActionPayload Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **adminActionId** | string |  |
| **adminActionSource** | string |  |
| **adminActionStatus** | string |  |
| **adminActionType** | string |  |
| **correlationId** | Guid |  |
| **createdTime** | DateTime |  |
| **isPartOfBulkUpdate** | bool |  |
| **key** | string |  |
| **name** | string |  |
| **newValue** | string |  |
| **oldValue** | string |  |
| **url** | string |  |
| **userEmail** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TenantSettingsActionType Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **SiteCreationSettingChanged** |  |
| **DeviceAccessPolicyChanged** |  |
| **SocialSettingUpdated** |  |
## UnifiedAuditRecord Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AuditData** | [AuditData](#auditdata-class) |  |
| **CreationDate** | DateTime |  |
| **Operation** | string |  |
| **RawAuditData** | string |  |
| **RecordId** | Guid |  |
| **RecordType** | int |  |
| **UserId** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CatalogManagementCategory Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **categoryColumnName** | string |  |
| **categoryDisplayName** | string |  |
| **categoryName** | string |  |
| **categoryType** | string |  |
| **groupCount** | int |  |
| **groups** | IList<[CatalogManagementGroup](#catalogmanagementgroup-class)> |  |
| **siteCount** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CatalogManagementCategorySource Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement



### Values

| Name | Summary |
|---|---|
| **BuiltIn** |  |
| **PropertyBag** |  |
| **CsvUpload** |  |
| **EntraIdExtensionAttribute** |  |
| **RestrictedContentDiscovery** |  |
## CatalogManagementCustomPropertyMap Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **lastAppliedSitePropertyMapping** | IDictionary<string, string> |  |
| **lastUpdatedTimeUtc** | DateTime |  |
| **maxSiteCount** | int |  |
| **pendingScanSlots** | IList<string> |  |
| **sitePropertyDisplayNames** | IDictionary<string, string> |  |
| **sitePropertyMapping** | IDictionary<string, string> |  |
| **sitePropertyScopeConfig** | [SitePropertyScopeConfig](#sitepropertyscopeconfig-class) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CatalogManagementGroup Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **groupDisplayName** | string |  |
| **groupId** | Guid |  |
| **groupName** | string |  |
| **siteCount** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CatalogManagementSchema Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **categories** | IList<[CatalogManagementCategory](#catalogmanagementcategory-class)> |  |
| **categoryCount** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CatalogManagementSettings Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **departmentDisplayName** | string |  |
| **extendedAttributes** | IList<[ExtendedAttributeSettings](#extendedattributesettings-class)> |  |
| **informationBarriersSegmentDisplayName** | string |  |
| **localeDisplayName** | string |  |
| **preferredDataLocationDisplayName** | string |  |
| **userTypeDisplayName** | string |  |
| **valueDisplayNames** | IList<[ValueDisplayNameSettings](#valuedisplaynamesettings-class)> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CatalogManagementStatus Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **adlsLastUploadFailure** | DateTime |  |
| **adlsLastUploadStart** | DateTime |  |
| **adlsLastUploadSuccess** | DateTime |  |
| **customSitePropertyDataLastUpdated** | DateTime |  |
| **displayNamesLastUpdated** | DateTime |  |
| **extendedPropertyMapLastUpdated** | DateTime |  |
| **schemaLastUpdated** | DateTime |  |
| **siteCategoriesCsvLastUploaded** | DateTime |  |
| **siteOwnerDataLastUpdated** | DateTime |  |
| **uploadToADLSStatus** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CustomSitePropertyData Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **property1** | string |  |
| **property10** | string |  |
| **property11** | string |  |
| **property12** | string |  |
| **property13** | string |  |
| **property14** | string |  |
| **property15** | string |  |
| **property16** | string |  |
| **property17** | string |  |
| **property18** | string |  |
| **property19** | string |  |
| **property2** | string |  |
| **property20** | string |  |
| **property3** | string |  |
| **property4** | string |  |
| **property5** | string |  |
| **property6** | string |  |
| **property7** | string |  |
| **property8** | string |  |
| **property9** | string |  |
| **siteId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ExtendedAttributeSettings Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **attributeNumber** | int |  |
| **description** | string |  |
| **displayName** | string |  |
| **isScanPending** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ExtendedPropertyMap Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **createdDate** | DateTime |  |
| **lastUpdatedTimeUtc** | DateTime |  |
| **properties** | IList<[Property](#property-class)> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ExtendedPropertyType Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement



### Values

| Name | Summary |
|---|---|
| **Locale** |  |
| **Department** |  |
| **UserType** |  |
| **PreferredDataLocation** |  |
| **InformationBarriersSegment** |  |
| **ExtensionAttribute1** |  |
| **ExtensionAttribute2** |  |
| **ExtensionAttribute3** |  |
| **ExtensionAttribute4** |  |
| **ExtensionAttribute5** |  |
| **ExtensionAttribute6** |  |
| **ExtensionAttribute7** |  |
| **ExtensionAttribute8** |  |
| **ExtensionAttribute9** |  |
| **ExtensionAttribute10** |  |
| **ExtensionAttribute11** |  |
| **ExtensionAttribute12** |  |
| **ExtensionAttribute13** |  |
| **ExtensionAttribute14** |  |
| **ExtensionAttribute15** |  |
| **EnableRCD** |  |
| **DisableRCD** |  |
## Property Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **propertyType** | [ExtendedPropertyType](#extendedpropertytype-enum) |  |
| **values** | IList<[PropertyValue](#propertyvalue-class)> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## PropertyValue Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **id** | Guid |  |
| **name** | string |  |
| **sites** | IList<Guid> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RcdCategoriesMap Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **groups** | IList<[RcdGroupMetadata](#rcdgroupmetadata-class)> |  |
| **quotaLimit** | int |  |
| **quotaUsed** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RcdCategoryDetailResult Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement

Base class: [RcdGroupMetadata](#rcdgroupmetadata-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **sites** | IList<[RcdSiteStatusDetail](#rcdsitestatusdetail-class)> |  |
| **TypeId** | string |  |
| **createdAt** | DateTime |  |
| **id** | Guid |  |
| **lastOperationResult** | string |  |
| **name** | string |  |
| **siteCount** | int |  |
| **status** | [RcdGroupStatus](#rcdgroupstatus-enum) |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RcdGroupDefinition Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **createdAt** | DateTime |  |
| **id** | Guid |  |
| **name** | string |  |
| **sites** | IList<string> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RcdGroupMetadata Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **createdAt** | DateTime |  |
| **id** | Guid |  |
| **lastOperationResult** | string |  |
| **name** | string |  |
| **siteCount** | int |  |
| **status** | [RcdGroupStatus](#rcdgroupstatus-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RcdGroupStatus Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Pending** |  |
| **Applying** |  |
| **Completed** |  |
| **PendingRevert** |  |
| **Reverting** |  |
| **Failed** |  |
## RcdOperationStatus Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement



### Values

| Name | Summary |
|---|---|
| **NotStarted** |  |
| **Success** |  |
| **Failed** |  |
| **InProgress** |  |
| **Skipped** |  |
| **Retry** |  |
## RcdOperationType Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Enable** |  |
| **Revert** |  |
## RcdSaveResult Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **quotaLimit** | int |  |
| **quotaUsed** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RcdSiteStatusDetail Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **applicationStatus** | [RcdOperationStatus](#rcdoperationstatus-enum) |  |
| **lastUpdated** | DateTime |  |
| **siteId** | Guid |  |
| **siteUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SiteOwnerData Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **department** | string |  |
| **extensionAttribute1** | string |  |
| **extensionAttribute10** | string |  |
| **extensionAttribute11** | string |  |
| **extensionAttribute12** | string |  |
| **extensionAttribute13** | string |  |
| **extensionAttribute14** | string |  |
| **extensionAttribute15** | string |  |
| **extensionAttribute2** | string |  |
| **extensionAttribute3** | string |  |
| **extensionAttribute4** | string |  |
| **extensionAttribute5** | string |  |
| **extensionAttribute6** | string |  |
| **extensionAttribute7** | string |  |
| **extensionAttribute8** | string |  |
| **extensionAttribute9** | string |  |
| **jobTitle** | string |  |
| **preferredDataLocation** | string |  |
| **preferredLanguage** | string |  |
| **userPrincipalName** | string |  |
| **userType** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SitePropertyScopeConfig Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **siteCount** | int |  |
| **sitesOption** | [SiteScopeOption](#sitescopeoption-enum) |  |
| **siteUrls** | IList<string> |  |
| **uploadedFileName** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SiteScopeOption Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement



### Values

| Name | Summary |
|---|---|
| **MostActive** |  |
| **Upload** |  |
## UploadedSiteCategory Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **description** | string |  |
| **displayName** | string |  |
| **groups** | IList<[UploadedSiteGroupDefinition](#uploadedsitegroupdefinition-class)> |  |
| **id** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## UploadedSiteCategoryMetadata Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **description** | string |  |
| **displayName** | string |  |
| **groups** | IList<[UploadedSiteGroupMetadata](#uploadedsitegroupmetadata-class)> |  |
| **id** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## UploadedSiteGroupDefinition Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **groupName** | string |  |
| **siteUrls** | IList<string> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## UploadedSiteGroupMetadata Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **groupName** | string |  |
| **siteCount** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ValueDisplayNameSettings Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.CatalogManagement

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **displayName** | string |  |
| **id** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AdaptiveCardConfig Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.Copilot

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **data** | [BaseRawDataSources](#baserawdatasources-class) |  |
| **featureName** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## BaseMetadata Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.Copilot

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## BaseRawDataSources Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.Copilot

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DisplayMessage** | string |  |
| **Metadata** | [BaseMetadata](#basemetadata-class) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CopilotTranspilerPayload Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.Copilot

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **StatementList** | IList<[TranspilerStatement](#transpilerstatement-class)> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CopilotTranspilerResponse Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.Copilot

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **data** | [TranspilerResponse](#transpilerresponse-class) |  |
| **errorMessage** | string |  |
| **isEligible** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ReportDetails Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.Copilot

Base class: [BaseRawDataSources](#baserawdatasources-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **Headers** | IList<string> |  |
| **ReportDownloadUrl** | string |  |
| **ReportRows** | IList<[ReportRow](#reportrow-class)> |  |
| **TypeId** | string |  |
| **DisplayMessage** | string |  |
| **Metadata** | [BaseMetadata](#basemetadata-class) |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ReportMetadata Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.Copilot

Base class: [BaseMetadata](#basemetadata-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **ReportMetadataDetails** | IDictionary<string, string> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ReportRow Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.Copilot

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Row** | IList<string> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TranspilerResponse Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.Copilot

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **config** | [AdaptiveCardConfig](#adaptivecardconfig-class) |  |
| **schemaVersion** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TranspilerStatement Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.Copilot

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Arguments** | IDictionary<string, string> |  |
| **Returns** | string |  |
| **StatementName** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ReportInsightsFeatureType Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.SPOAdminReportInsights



### Values

| Name | Summary |
|---|---|
| **TenantAdminSitePermissions** |  |
| **TenantAdminSiteLifecycle** |  |
| **TenantAdminCatalogManagement** |  |
| **TenantAdminSiteStorageDetails** |  |
| **TenantAdminAppIntelligence** |  |
## DatasetMetadataInfo Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.SPOAdminReportInsights.Models

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **createdDate** | string |  |
| **createdInADLSDate** | string |  |
| **downloadUrl** | string |  |
| **id** | string |  |
| **lastSyncedDate** | string |  |
| **lastSyncedInADLSDate** | string |  |
| **subType** | string |  |
| **uploadFileToADLSProgressStatus** | string |  |
| **window** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## DatasetMetadataRequestInfo Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.SPOAdminReportInsights.Models

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **feature** | string |  |
| **reportName** | string |  |
| **subTypes** | IList<string> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## DatasetMetadataResponse Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.SPOAdminReportInsights.Models

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **appIntelligence** | IList<[DatasetMetadataInfo](#datasetmetadatainfo-class)> |  |
| **catalogManagement** | IList<[DatasetMetadataInfo](#datasetmetadatainfo-class)> |  |
| **featureId** | string |  |
| **sitePermissions** | IList<[DatasetMetadataInfo](#datasetmetadatainfo-class)> |  |
| **siteStorageDetails** | IList<[DatasetMetadataInfo](#datasetmetadatainfo-class)> |  |
| **TenantAdminSiteLifeCycle** | IList<[DatasetMetadataInfo](#datasetmetadatainfo-class)> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## DatasetPolicyMetadataInfo Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.SPOAdminReportInsights.Models

Base class: [DatasetMetadataInfo](#datasetmetadatainfo-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **feature** | string |  |
| **featureId** | string |  |
| **isPreviewRun** | string |  |
| **policyName** | string |  |
| **totalSites** | string |  |
| **TypeId** | string |  |
| **createdDate** | string |  |
| **createdInADLSDate** | string |  |
| **downloadUrl** | string |  |
| **id** | string |  |
| **lastSyncedDate** | string |  |
| **lastSyncedInADLSDate** | string |  |
| **subType** | string |  |
| **uploadFileToADLSProgressStatus** | string |  |
| **window** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## DatasetType Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.SPOAdminReportInsights.Models



### Values

| Name | Summary |
|---|---|
| **SitePermissions** |  |
| **SitePermissionsWithRiskScore** |  |
| **InactiveSitePolicy** |  |
| **SiteOwnershipPolicy** |  |
| **ContentManagementAssessmentPolicy** |  |
| **ChangeHistory** |  |
| **CatalogManagementReport** |  |
| **TestReport** |  |
| **Unknown** |  |
| **SiteStorageDetails** |  |
| **AppIntelligenceAssessment** |  |
| **AppIntelligenceDetail** |  |
## FilteredReportExportMetadata Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.SPOAdminReportInsights.Models

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **exportedRecordsCount** | long |  |
| **fileRedirectUrl** | string |  |
| **totalMatchingRecordsCount** | long |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ReportQueryResponse Class

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.SPOAdminReportInsights.Models

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **exportMetadata** | [FilteredReportExportMetadata](#filteredreportexportmetadata-class) |  |
| **reportData** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ReportTimeWindow Enum

Namespace: Microsoft.SharePoint.Administration.TenantAdmin.SPOAdminReportInsights.Models



### Values

| Name | Summary |
|---|---|
| **Last1Day** |  |
| **Last7Days** |  |
| **Last14Days** |  |
| **Last28Days** |  |
## AgreementsSolutionBillingOperation Enum

Namespace: Microsoft.SharePoint.Agreements.Billing



### Values

| Name | Summary |
|---|---|
| **CreateAgreement** |  |
## ApprovalsController Class

Namespace: Microsoft.SharePoint.Agreements.Controllers



### Methods

| Name | Returns | Summary |
|---|---|---|
| **ApproveItemApprovalRequest([List](#list-class) list, [ApproveItemApprovalRequestPayload](#approveitemapprovalrequestpayload-class) approveItemApprovalRequestPayload)** | void |  |
| **CancelItemApprovalRequest([List](#list-class) list, [CancelItemApprovalRequestPayload](#cancelitemapprovalrequestpayload-class) cancelItemApprovalRequestPayload)** | void |  |
| **CreateItemApprovalRequest([List](#list-class) list, [CreateItemApprovalRequestPayload](#createitemapprovalrequestpayload-class) createItemApprovalRequestPayload)** | ClientResult<string> |  |
| **RejectItemApprovalRequest([List](#list-class) list, [RejectItemApprovalRequestPayload](#rejectitemapprovalrequestpayload-class) rejectItemApprovalRequestPayload)** | void |  |
## ApproveItemApprovalRequestPayload Class

Namespace: Microsoft.SharePoint.Agreements.Models

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **approvalId** | string |  |
| **comments** | string |  |
| **itemId** | string |  |
| **url** | string |  |
| **version** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CancelItemApprovalRequestPayload Class

Namespace: Microsoft.SharePoint.Agreements.Models

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **approvalId** | string |  |
| **itemId** | string |  |
| **makeDocumentDraft** | bool |  |
| **url** | string |  |
| **version** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CreateItemApprovalRequestPayload Class

Namespace: Microsoft.SharePoint.Agreements.Models

Base class: [ApprovalsCreateRequestParameters](#approvalscreaterequestparameters-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **approvalConfig** | string |  |
| **restrictDocEdit** | bool |  |
| **TypeId** | string |  |
| **approvers** | string |  |
| **awaitAll** | bool |  |
| **details** | string |  |
| **itemId** | string |  |
| **itemUrlType** | [ListItemUrlType](#listitemurltype-enum) |  |
| **listId** | string |  |
| **markDocAsFinal** | bool |  |
| **title** | string |  |
| **url** | string |  |
| **version** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FieldCreationParameters Class

Namespace: Microsoft.SharePoint.Agreements.Models

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DataSource** | string |  |
| **DataType** | string |  |
| **Description** | string |  |
| **Title** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FieldInsertionItem Class

Namespace: Microsoft.SharePoint.Agreements.Models

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Content** | string |  |
| **DataType** | string |  |
| **Name** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FieldInsertionPayload Class

Namespace: Microsoft.SharePoint.Agreements.Models

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Items** | [FieldInsertionItem](#fieldinsertionitem-class)[] |  |
| **TemplateUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FieldItemInsertionDetails Class

Namespace: Microsoft.SharePoint.Agreements.Models

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ColumnId** | string |  |
| **DataType** | string |  |
| **FieldId** | string |  |
| **Occurrences** | int |  |
| **Text** | string |  |
| **Title** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RejectItemApprovalRequestPayload Class

Namespace: Microsoft.SharePoint.Agreements.Models

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **approvalId** | string |  |
| **comments** | string |  |
| **itemId** | string |  |
| **url** | string |  |
| **version** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TemplateCreationParameters Class

Namespace: Microsoft.SharePoint.Agreements.Models

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **SourceFileUniqueId** | string |  |
| **SourceLibraryId** | string |  |
| **TemplateName** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ClientPeoplePickerQueryParameters Class

Namespace: Microsoft.SharePoint.ApplicationPages.ClientPickerQuery

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AllowEmailAddresses** | bool |  |
| **AllowMultipleEntities** | bool |  |
| **AllowOnlyEmailAddresses** | bool |  |
| **AllUrlZones** | bool |  |
| **EnabledClaimProviders** | string |  |
| **ForceClaims** | bool |  |
| **MaximumEntitySuggestions** | int |  |
| **PrincipalSource** | [PrincipalSource](#principalsource-enum) |  |
| **PrincipalType** | [PrincipalType](#principaltype-enum) |  |
| **QuerySettings** | [PeoplePickerQuerySettings](#peoplepickerquerysettings-class) |  |
| **QueryString** | string |  |
| **Required** | bool |  |
| **SharePointGroupID** | int |  |
| **UrlZone** | [UrlZone](#urlzone-enum) |  |
| **UrlZoneSpecified** | bool |  |
| **UseSubstrateSearch** | bool |  |
| **Web** | [Web](#web-class) |  |
| **WebApplicationID** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ClientPeoplePickerWebServiceInterface Class

Namespace: Microsoft.SharePoint.ApplicationPages.ClientPickerQuery



### Methods

| Name | Returns | Summary |
|---|---|---|
| **ClientPeoplePickerResolveUser(ClientRuntimeContext context, [ClientPeoplePickerQueryParameters](#clientpeoplepickerqueryparameters-class) queryParams)** | ClientResult<string> |  |
| **ClientPeoplePickerSearchUser(ClientRuntimeContext context, [ClientPeoplePickerQueryParameters](#clientpeoplepickerqueryparameters-class) queryParams)** | ClientResult<string> |  |
| **GetPickerEntityInformation(ClientRuntimeContext context, [PickerEntityInformationRequest](#pickerentityinformationrequest-class) entityInformationRequest)** | [PickerEntityInformation](#pickerentityinformation-class) |  |
## PeoplePickerQuerySettings Class

Namespace: Microsoft.SharePoint.ApplicationPages.ClientPickerQuery

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ExcludeAllUsersOnTenantClaim** | bool |  |
| **IsSharing** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## PickerEntityInformation Class

Namespace: Microsoft.SharePoint.ApplicationPages.ClientPickerQuery

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Entity** | [PickerEntityInformationRequest](#pickerentityinformationrequest-class) |  |
| **TotalMemberCount** | int |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **PickerEntityInformation(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## PickerEntityInformationPropertyNames Class

Namespace: Microsoft.SharePoint.ApplicationPages.ClientPickerQuery



### Fields

| Name | Type | Summary |
|---|---|---|
| **Entity** | string |  |
| **TotalMemberCount** | string |  |
## PickerEntityInformationRequest Class

Namespace: Microsoft.SharePoint.ApplicationPages.ClientPickerQuery

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **EmailAddress** | string |  |
| **GroupId** | int |  |
| **Key** | string |  |
| **PrincipalType** | [PrincipalType](#principaltype-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPACSServicePrincipalInfo Class

Namespace: Microsoft.SharePoint.Authentication

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **appDomains** | IEnumerable<string> |  |
| **appId** | Guid |  |
| **appIdentifier** | string |  |
| **redirectUri** | string |  |
| **title** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## BaselineSecurityModeThirdPartyAppHPASetting Class

Namespace: Microsoft.SharePoint.AuthPolicy

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AdditionalApps** | IList<string> |  |
| **Allowlist** | IList<string> |  |
| **Block3PHPA** | bool |  |
| **RemovedApps** | IList<string> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## JITDlpExecutionMode Enum

Namespace: Microsoft.SharePoint.AuthPolicy



### Values

| Name | Summary |
|---|---|
| **Enforce** |  |
| **Audit** |  |
## SPJitDlpPolicyData Class

Namespace: Microsoft.SharePoint.AuthPolicy

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ExecutionMode** | [JITDlpExecutionMode](#jitdlpexecutionmode-enum) |  |
| **IsPolicyEnabled** | bool |  |
| **ODBSensitivityRefreshWindowInHours** | ushort |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## OrgAssetsLibraryConfigParam Class

Namespace: Microsoft.SharePoint.BrandCenter

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **IsCopilotSearchable** | bool |  |
| **IsCopilotSearchablePresent** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## BusinessAppMigrationOperationStatus Enum

Namespace: Microsoft.SharePoint.BusinessApps



### Values

| Name | Summary |
|---|---|
| **Running** |  |
| **Succeeded** |  |
| **UserInteractionRequired** |  |
| **Failed** |  |
| **Invalid** |  |
## AccessRequests Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **ChangeRequestStatus(ClientRuntimeContext context, int itemId, int newStatus, string convStr, string permType, int permissionLevel)** | void |  |
| **ChangeRequestStatusBulk(ClientRuntimeContext context, IList<int> requestIds, int newStatus)** | void |  |
| **UpdateConversation(ClientRuntimeContext context, int itemId, string convStr, [Web](#web-class) web)** | void |  |
## AddFieldOptions Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **DefaultValue** |  |
| **AddToDefaultContentType** |  |
| **AddToNoContentType** |  |
| **AddToAllContentTypes** |  |
| **AddFieldInternalNameHint** |  |
| **AddFieldToDefaultView** |  |
| **AddFieldCheckDisplayName** |  |
## AdditionalAccessStatus Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Pending** |  |
| **Approved** |  |
| **Denied** |  |
| **None** |  |
## AdditionalAccessStatusResponseCode Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Success** |  |
| **AccessDenied** |  |
| **UnknownError** |  |
| **AdditionalAccessRequestDisabled** |  |
## AgreementController Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **AddField([List](#list-class) fieldLibrary, [FieldCreationParameters](#fieldcreationparameters-class) fieldCreationParameters)** | [ListItem](#listitem-class) |  |
| **CreateAgreementFolder([Web](#web-class) web, string CategoryId, bool UpdatePermissions)** | ClientResult<[CreateAgreementFolderInfo](#createagreementfolderinfo-class)> |  |
| **CreateAgreementLibrary([Web](#web-class) web, string LibraryCategoryName, string Description)** | [List](#list-class) |  |
| **GetAgreement([Web](#web-class) web, string AgreementNumber)** | ClientResult<[AgreementMetaData](#agreementmetadata-class)> |  |
| **GetAgreementCountries([Web](#web-class) web)** | IEnumerable<[AgreementCountryResponse](#agreementcountryresponse-class)> |  |
| **GetAgreementDocuments([Web](#web-class) web, string folderUrl)** | IEnumerable<[AgreementDocument](#agreementdocument-class)> |  |
| **GetAgreementLocation([Web](#web-class) web, Guid categoryId)** | ClientResult<[AgreementLocationData](#agreementlocationdata-class)> |  |
| **GetAgreements([Web](#web-class) web, [AgreementSearchParameters](#agreementsearchparameters-class) agreementSearchParameters)** | IEnumerable<[AgreementMetaData](#agreementmetadata-class)> |  |
| **GetNextAgreementWorkFlow([Web](#web-class) web, [SPAgreementState](#spagreementstate-enum) agreementState, [GetNextAgreementWorkFlowRequest](#getnextagreementworkflowrequest-class) getNextAgreementWorkFlowRequest)** | ClientResult<[AgreementWorkFlowResponse](#agreementworkflowresponse-class)> |  |
| **IsAgreementsSolutionOperationAllowed([Web](#web-class) web, string agreementsSolutionOperation)** | ClientResult<bool> |  |
| **IsApprovalConfiguredForAgreement([List](#list-class) list, string agreementUrl)** | ClientResult<bool> |  |
| **IsPAYGConfiguredForAgreementsSolution([Web](#web-class) web, [AgreementsSolutionBillingOperation](#agreementssolutionbillingoperation-enum) agreementsSolutionBillingOperation)** | ClientResult<bool> |  |
| **IsUserLicensedForSharePointContentSolution([Web](#web-class) web)** | ClientResult<bool> |  |
| **MakeDocumentDraft([ListItem](#listitem-class) listItem)** | void |  |
| **PublishAgreement([ListItem](#listitem-class) listItem)** | void |  |
| **PublishTemplate([List](#list-class) modernTemplateLibrary, [PublishModernTemplatePayload](#publishmoderntemplatepayload-class) payload)** | void |  |
| **SetAgreementLocation([Web](#web-class) web, Guid categoryId, [AgreementLocation](#agreementlocation-class) agreementLocation)** | void |  |
| **UpdateAgreementESignConfig([List](#list-class) list, [UpdateAgreementESignConfigPayload](#updateagreementesignconfigpayload-class) updatedESignConfig)** | void |  |
| **UpdateAgreementMetaData([List](#list-class) list, [UpdateAgreementMetaDataPayload](#updateagreementmetadatapayload-class) updateData)** | void |  |
| **UpdateAgreementState([List](#list-class) list, [UpdateAgreementStatePayload](#updateagreementstatepayload-class) updateAgreementStatePayload)** | void |  |
| **UpdateUploadedAgreementMetadata([List](#list-class) list, [UpdateUploadedAgreementMetadataPayload](#updateuploadedagreementmetadatapayload-class) updateUploadedAgreementMetadataPayload)** | void |  |
| **UpdateUploadedAgreementSupportingDocumentMetadata([List](#list-class) list, [UpdateUploadedAgreementMetadataPayload](#updateuploadedagreementmetadatapayload-class) updateUploadedAgreementMetadataPayload)** | void |  |
| **UploadAgreementSolutionDocument([Web](#web-class) web, Stream fileStream, string agreementFolderUrl, string fileName, string categoryId, string documentType, string country, string language, string state)** | ClientResult<[UploadDocumentInfo](#uploaddocumentinfo-class)> |  |
## AgreementCountryResponse Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CountryKey** | string |  |
| **DisplayName** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AgreementDataPair Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Count** | int |  |
| **Name** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AgreementDocument Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DocumentType** | string |  |
| **DocumentUrl** | string |  |
| **IsActive** | bool |  |
| **LinkedPDFs** | IEnumerable<string> |  |
| **State** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AgreementDocumentsInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Documents** | IEnumerable<[AgreementDocument](#agreementdocument-class)> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AgreementImportData Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ExtractionPending** | int |  |
| **UserConfirmationPending** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AgreementLocation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CategoryLabel** | string |  |
| **FolderId** | int |  |
| **LibraryId** | Guid |  |
| **SiteId** | Guid |  |
| **WebId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AgreementLocationData Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **LibraryId** | string |  |
| **SiteId** | string |  |
| **WebId** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AgreementMetaData Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AgreementNumber** | string |  |
| **Category** | string |  |
| **Country** | string |  |
| **CreatedBy** | string |  |
| **CreatedTime** | string |  |
| **Documents** | IEnumerable<[AgreementDocument](#agreementdocument-class)> |  |
| **EndDate** | string |  |
| **FirstParty** | string |  |
| **Language** | string |  |
| **Name** | string |  |
| **Owner** | string |  |
| **SecondParty** | string |  |
| **SiteId** | string |  |
| **StartDate** | string |  |
| **State** | string |  |
| **TotalValue** | string |  |
| **Url** | string |  |
| **WebId** | string |  |
| **WebUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AgreementPermissionsController Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **AssignContributorRoleToUser([ListItem](#listitem-class) listItem, string userEmail)** | void |  |
| **DoesUserHaveEditAccessOnParent([ListItem](#listitem-class) listItem)** | ClientResult<bool> |  |
| **GrantAllUsersReadAccess([ListItem](#listitem-class) listItem)** | void |  |
| **RestorePermissionsFromParent([ListItem](#listitem-class) listItem)** | void |  |
## AgreementPermissionsData Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CanAddAmendment** | bool |  |
| **CanCreateAgreement** | bool |  |
| **CanCreateTemplate** | bool |  |
| **CanImportAgreement** | bool |  |
| **CanUploadSignedVersion** | bool |  |
| **IsWorkspaceOwner** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AgreementReportBaseData Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ByExpirationStatus** | IList<[AgreementDataPair](#agreementdatapair-class)> |  |
| **ErrorMessage** | string |  |
| **Expired** | int |  |
| **InEffect** | int |  |
| **InProgressByState** | IList<[AgreementDataPair](#agreementdatapair-class)> |  |
| **NearExpiration** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AgreementReportFilter Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Category** | string |  |
| **FirstParty** | string |  |
| **Language** | string |  |
| **Location** | string |  |
| **Owner** | string |  |
| **SecondParty** | string |  |
| **State** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AgreementReportsController Class

Namespace: Microsoft.SharePoint.Client



## AgreementSearchParameters Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AgreementNumber** | string |  |
| **Category** | string |  |
| **Owner** | string |  |
| **RowLimit** | int |  |
| **StartRow** | int |  |
| **State** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AgreementsSolutionEnabledSitesResponse Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Sites** | IEnumerable<[SPAgreementsSite](#spagreementssite-class)> |  |
| **SkipToken** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AgreementsSolutionFileContext Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CategoryId** | string |  |
| **CategoryTermSetId** | string |  |
| **CheckOutType** | int |  |
| **CurrentVersion** | string |  |
| **DoesUserHaveEditPermissionOnParent** | bool |  |
| **EffectiveBasePermissions** | [EffectiveBasePermissions](#effectivebasepermissions-class) |  |
| **FieldLibrary** | [LibraryDetails](#librarydetails-class) |  |
| **FileProperties** | IDictionary<string, string> |  |
| **FileRelativePath** | string |  |
| **FolderPathFullUrl** | string |  |
| **IsAgreementsSolutionFile** | bool |  |
| **LastPublishedVersion** | string |  |
| **ListId** | string |  |
| **ListItemId** | string |  |
| **ListItemProperties** | IDictionary<string, string> |  |
| **ListItemUniqueId** | string |  |
| **ModernTemplateLibrary** | [LibraryDetails](#librarydetails-class) |  |
| **ParentLibrary** | [LibraryDetails](#librarydetails-class) |  |
| **SiteId** | string |  |
| **SnippetLibrary** | [LibraryDetails](#librarydetails-class) |  |
| **TargetLibrary** | [DestinationLibraryInfo](#destinationlibraryinfo-class) |  |
| **WebId** | string |  |
| **WebServerRelativeUrl** | string |  |
| **WebUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AgreementSummaryData Class

Namespace: Microsoft.SharePoint.Client

Base class: [AgreementReportBaseData](#agreementreportbasedata-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **ByCategory** | IList<[AgreementDataPair](#agreementdatapair-class)> |  |
| **ByExpirationYear** | IList<[AgreementDataPair](#agreementdatapair-class)> |  |
| **ByFirstParty** | IList<[AgreementDataPair](#agreementdatapair-class)> |  |
| **ByRenewalYear** | IList<[AgreementDataPair](#agreementdatapair-class)> |  |
| **BySecondParty** | IList<[AgreementDataPair](#agreementdatapair-class)> |  |
| **Evergreen** | int |  |
| **TypeId** | string |  |
| **ByExpirationStatus** | IList<[AgreementDataPair](#agreementdatapair-class)> |  |
| **ErrorMessage** | string |  |
| **Expired** | int |  |
| **InEffect** | int |  |
| **InProgressByState** | IList<[AgreementDataPair](#agreementdatapair-class)> |  |
| **NearExpiration** | int |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AgreementWorkFlowResponse Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **NextWorkFlow** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## Alert Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AlertFrequency** | [AlertFrequency](#alertfrequency-enum) |  |
| **AlertTemplateName** | string |  |
| **AlertTime** | DateTime |  |
| **AlertType** | [AlertType](#alerttype-enum) |  |
| **AllProperties** | [PropertyValues](#propertyvalues-class) |  |
| **AlwaysNotify** | bool |  |
| **DeliveryChannels** | [AlertDeliveryChannel](#alertdeliverychannel-enum) |  |
| **EventType** | [AlertEventType](#alerteventtype-enum) |  |
| **Filter** | string |  |
| **ID** | Guid |  |
| **Item** | [ListItem](#listitem-class) |  |
| **ItemID** | int |  |
| **List** | [List](#list-class) |  |
| **ListID** | Guid |  |
| **ListUrl** | string |  |
| **Properties** | IDictionary<string, string> |  |
| **Status** | [AlertStatus](#alertstatus-enum) |  |
| **Title** | string |  |
| **User** | [User](#user-class) |  |
| **UserId** | int |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **Alert(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **UpdateAlert()** | void |  |
## AlertCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[Alert](#alert-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [Alert](#alert-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **AlertCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Add([AlertCreationInformation](#alertcreationinformation-class) alertCreationInformation)** | ClientResult<Guid> |  |
| **Contains(Guid idAlert)** | ClientResult<bool> |  |
| **DeleteAlert(Guid idAlert)** | void |  |
| **DeleteAlertAtIndex(int index)** | void |  |
| **GetById(Guid idAlert)** | [Alert](#alert-class) |  |
## AlertCreationInformation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AlertFrequency** | [AlertFrequency](#alertfrequency-enum) |  |
| **AlertTemplateName** | string |  |
| **AlertTime** | DateTime |  |
| **AlertType** | [AlertType](#alerttype-enum) |  |
| **AlwaysNotify** | bool |  |
| **DeliveryChannels** | [AlertDeliveryChannel](#alertdeliverychannel-enum) |  |
| **EventType** | [AlertEventType](#alerteventtype-enum) |  |
| **EventTypeBitmask** | int |  |
| **Filter** | string |  |
| **Item** | [ListItem](#listitem-class) |  |
| **List** | [List](#list-class) |  |
| **Properties** | IDictionary<string, string> |  |
| **Status** | [AlertStatus](#alertstatus-enum) |  |
| **Title** | string |  |
| **User** | [User](#user-class) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AlertDeliveryChannel Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Email** |  |
| **Sms** |  |
| **Content** |  |
## AlertEventType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **AddObject** |  |
| **ModifyObject** |  |
| **DeleteObject** |  |
| **Discussion** |  |
| **All** |  |
## AlertFrequency Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Immediate** |  |
| **Daily** |  |
| **Weekly** |  |
## AlertObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AllProperties** | string |  |
| **Item** | string |  |
| **List** | string |  |
| **User** | string |  |
## AlertPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AlertFrequency** | string |  |
| **AlertTemplateName** | string |  |
| **AlertTime** | string |  |
| **AlertType** | string |  |
| **AlwaysNotify** | string |  |
| **DeliveryChannels** | string |  |
| **EventType** | string |  |
| **Filter** | string |  |
| **ID** | string |  |
| **ItemID** | string |  |
| **ListID** | string |  |
| **ListUrl** | string |  |
| **Properties** | string |  |
| **Status** | string |  |
| **Title** | string |  |
| **UserId** | string |  |
## AlertStatus Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **On** |  |
| **Off** |  |
| **Error** |  |
## AlertType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **List** |  |
| **Item** |  |
| **Custom** |  |
## AlternateUrl Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Uri** | string |  |
| **UrlZone** | [UrlZone](#urlzone-enum) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **AlternateUrl(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## AlternateUrlPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Uri** | string |  |
| **UrlZone** | string |  |
## AnonymousLinkType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **View** |  |
| **Edit** |  |
| **ViewUpload** |  |
## App Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AssetId** | string |  |
| **ContentMarket** | string |  |
| **VersionString** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **App(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## AppCatalog Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetAppDetails(ClientRuntimeContext context, [Web](#web-class) web, [AppInstance](#appinstance-class) appInstance)** | [AppDetails](#appdetails-class) |  |
| **GetAppInstance(ClientRuntimeContext context, [Web](#web-class) web, Guid appInstanceId)** | [AppInstance](#appinstance-class) |  |
| **GetAppInstances(ClientRuntimeContext context, [Web](#web-class) web)** | ClientObjectList<[AppInstance](#appinstance-class)> |  |
| **GetAppPermissionDescriptions(ClientRuntimeContext context, [Web](#web-class) web, [AppInstance](#appinstance-class) appInstance)** | ClientArrayResult<string> |  |
| **GetDeveloperSiteAppInstancesByIds(ClientRuntimeContext context, [Site](#site-class) site, Guid[] appInstanceIds)** | ClientObjectList<[AppInstance](#appinstance-class)> |  |
| **IsAppSideloadingEnabled(ClientRuntimeContext context)** | ClientResult<bool> |  |
## AppConfiguration Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AppSettingsInTeams** | [AppSettingsInTeams](#appsettingsinteams-class) |  |
| **DashboardItems** | IList<[DashboardItem](#dashboarditem-class)> |  |
| **PivotItems** | IList<[PivotItem](#pivotitem-class)> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **AppConfiguration(ClientRuntimeContext context)** |  |
| **AppConfiguration(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Update()** | void |  |
## AppConfigurationPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AppSettingsInTeams** | string |  |
| **DashboardItems** | string |  |
| **PivotItems** | string |  |
## AppInstance Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AppPrincipalId** | string |  |
| **AppWebFullUrl** | string |  |
| **Id** | Guid |  |
| **ImageFallbackUrl** | string |  |
| **ImageUrl** | string |  |
| **InError** | bool |  |
| **StartPage** | string |  |
| **PackageFingerprint** | byte[] |  |
| **ProductId** | Guid |  |
| **RemoteAppUrl** | string |  |
| **SettingsPageUrl** | string |  |
| **SiteId** | Guid |  |
| **Status** | [AppInstanceStatus](#appinstancestatus-enum) |  |
| **Title** | string |  |
| **WebId** | Guid |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **AppInstance(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **CancelAllJobs()** | ClientResult<bool> |  |
| **GetAppIcon(ClientRuntimeContext context, [Web](#web-class) hostWeb, Guid appinstanceId, byte[] packageFingerprint)** | [AppIconInfo](#appiconinfo-class) |  |
| **GetErrorDetails()** | ClientObjectList<[AppInstanceErrorDetails](#appinstanceerrordetails-class)> |  |
| **GetPreviousAppVersion()** | [App](#app-class) |  |
| **Install()** | ClientResult<Guid> |  |
| **isClientSideComponent([Web](#web-class) web)** | ClientResult<bool> |  |
| **Recycle()** | ClientResult<Guid> |  |
| **Restore()** | ClientResult<Guid> |  |
| **RetrieveAppDatabaseConnectionString(ClientRuntimeContext context)** | ClientResult<string> |  |
| **RetryAllJobs()** | void |  |
| **Uninstall()** | ClientResult<Guid> |  |
| **Upgrade(Stream appPackageStream)** | void |  |
## AppInstanceErrorDetails Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CorrelationId** | Guid |  |
| **ErrorDetail** | string |  |
| **ErrorType** | [AppInstanceErrorType](#appinstanceerrortype-enum) |  |
| **ErrorTypeName** | string |  |
| **ExceptionMessage** | string |  |
| **Source** | [AppInstanceErrorSource](#appinstanceerrorsource-enum) |  |
| **SourceName** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **AppInstanceErrorDetails(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## AppInstanceErrorDetailsPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **CorrelationId** | string |  |
| **ErrorDetail** | string |  |
| **ErrorType** | string |  |
| **ErrorTypeName** | string |  |
| **ExceptionMessage** | string |  |
| **Source** | string |  |
| **SourceName** | string |  |
## AppInstanceErrorSource Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Common** |  |
| **AppWeb** |  |
| **ParentWeb** |  |
| **RemoteWebSite** |  |
| **Database** |  |
| **OfficeExtension** |  |
| **EventCallouts** |  |
| **Finalization** |  |
## AppInstanceErrorType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Transient** |  |
| **Configuration** |  |
| **App** |  |
## AppInstancePropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AppPrincipalId** | string |  |
| **AppWebFullUrl** | string |  |
| **Id** | string |  |
| **ImageFallbackUrl** | string |  |
| **ImageUrl** | string |  |
| **InError** | string |  |
| **StartPage** | string |  |
| **PackageFingerprint** | string |  |
| **ProductId** | string |  |
| **RemoteAppUrl** | string |  |
| **SettingsPageUrl** | string |  |
| **SiteId** | string |  |
| **Status** | string |  |
| **Title** | string |  |
| **WebId** | string |  |
## AppInstanceStatus Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **InvalidStatus** |  |
| **Installing** |  |
| **Uninstalling** |  |
| **Installed** |  |
| **Canceling** |  |
| **Upgrading** |  |
| **Initialized** |  |
| **UpgradeCanceling** |  |
| **Disabling** |  |
| **Disabled** |  |
| **SecretRolling** |  |
| **Recycling** |  |
| **Recycled** |  |
| **Restoring** |  |
| **RestoreCanceling** |  |
## AppLicense Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **RawXMLLicenseToken** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AppLicenseCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObjectCollection<[AppLicense](#applicense-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **TypeId** | string |  |
| **ChildItemsName** | string |  |
| **Count** | int |  |
| **Item** | [AppLicense](#applicense-class) |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AppLicenseType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **PerpetualMultiUser** |  |
| **PerpetualAllUsers** |  |
| **TrialMultiUser** |  |
| **TrialAllUsers** |  |
## AppPrincipal Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DisplayName** | string |  |
| **EndpointAuthorities** | IEnumerable<string> |  |
| **NameIdentifier** | string |  |
| **RedirectAddresses** | IEnumerable<string> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **AppPrincipal(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## AppPrincipalConfiguration Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ApplicationEndpointAuthorities** | IList<string> |  |
| **ApplicationPrincipalNames** | IList<string> |  |
| **NameIdentifier** | string |  |
| **RedirectAddresses** | IList<string> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AppPrincipalCredential Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **AppPrincipalCredential(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **CreateFromKeyGroup(ClientRuntimeContext context, Guid keyGroupIdentifier)** | [AppPrincipalCredential](#appprincipalcredential-class) |  |
| **CreateFromSymmetricKey(ClientRuntimeContext context, string symmetricKey, DateTime notBefore, DateTime notAfter)** | [AppPrincipalCredential](#appprincipalcredential-class) |  |
## AppPrincipalCredentialReference Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Id** | Guid |  |
| **NameIdentifier** | string |  |
| **NotAfter** | DateTime |  |
| **NotBefore** | DateTime |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AppPrincipalIdentityProvider Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **AppPrincipalIdentityProvider(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetExternal(ClientRuntimeContext Context)** | [AppPrincipalIdentityProvider](#appprincipalidentityprovider-class) |  |
## AppPrincipalManager Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **AppPrincipalManager(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **AddAppPrincipalCredential([AppPrincipal](#appprincipal-class) appPrincipal, [AppPrincipalCredential](#appprincipalcredential-class) credential)** | void |  |
| **CreateAppPrincipal([ExternalAppPrincipalCreationParameters](#externalappprincipalcreationparameters-class) parameters)** | [AppPrincipal](#appprincipal-class) |  |
| **DeleteAppPrincipal([AppPrincipal](#appprincipal-class) appPrincipal)** | void |  |
| **DeleteAppPrincipalCredential([AppPrincipalCredentialReference](#appprincipalcredentialreference-class) credentialReference)** | void |  |
| **GetAppPrincipalConfiguration([AppPrincipal](#appprincipal-class) appPrincipal)** | ClientResult<[AppPrincipalConfiguration](#appprincipalconfiguration-class)> |  |
| **GetAppPrincipalCredentials([AppPrincipal](#appprincipal-class) appPrincipal)** | IEnumerable<[AppPrincipalCredentialReference](#appprincipalcredentialreference-class)> |  |
| **GetManager(ClientRuntimeContext context, [Web](#web-class) web)** | [AppPrincipalManager](#appprincipalmanager-class) |  |
| **LookupAppPrincipal([AppPrincipalIdentityProvider](#appprincipalidentityprovider-class) identityProvider, [AppPrincipalName](#appprincipalname-class) appPrincipalName)** | [AppPrincipal](#appprincipal-class) |  |
| **SetAppPrincipalConfiguration([AppPrincipalConfiguration](#appprincipalconfiguration-class) appPrincipalConfiguration)** | void |  |
## AppPrincipalName Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **AppPrincipalName(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **CreateFromAppPrincipalIdentifier(ClientRuntimeContext context, string appPrincipalIdentifier)** | [AppPrincipalName](#appprincipalname-class) |  |
| **CreateFromNameIdentifier(ClientRuntimeContext context, string nameIdentifier)** | [AppPrincipalName](#appprincipalname-class) |  |
## AppPrincipalPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **DisplayName** | string |  |
| **EndpointAuthorities** | string |  |
| **NameIdentifier** | string |  |
| **RedirectAddresses** | string |  |
## AppProperties Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AppSettingsEnabled** | bool |  |
| **Description** | string |  |
| **EulaUrl** | string |  |
| **IsAnonymous** | bool |  |
| **IsDisabled** | bool |  |
| **ManagedDeploymentEnabled** | bool |  |
| **ManagePermissionsEnabled** | bool |  |
| **ManageSeatsEnabled** | bool |  |
| **MonitoringEnabled** | bool |  |
| **Publisher** | string |  |
| **RemoveEnabled** | bool |  |
| **SideLoadEnabled** | bool |  |
| **SupportUrl** | string |  |
| **ViewInMarketPlaceEnabled** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AppPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AssetId** | string |  |
| **ContentMarket** | string |  |
| **VersionString** | string |  |
## ApprovalRequest Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Actions** | string |  |
| **AllowCancel** | bool |  |
| **AllowRespond** | bool |  |
| **AllowResubmit** | bool |  |
| **Approvers** | string |  |
| **AwaitAll** | bool |  |
| **CurrentStepNumber** | int |  |
| **Details** | string |  |
| **Id** | string |  |
| **PartnerMetadata** | string |  |
| **Priority** | int |  |
| **RequestType** | string |  |
| **Responses** | string |  |
| **Status** | int |  |
| **Title** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ApprovalRequest(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ApprovalRequestPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Actions** | string |  |
| **AllowCancel** | string |  |
| **AllowRespond** | string |  |
| **AllowResubmit** | string |  |
| **Approvers** | string |  |
| **AwaitAll** | string |  |
| **CurrentStepNumber** | string |  |
| **Details** | string |  |
| **Id** | string |  |
| **PartnerMetadata** | string |  |
| **Priority** | string |  |
| **RequestType** | string |  |
| **Responses** | string |  |
| **Status** | string |  |
| **Title** | string |  |
## Approvals Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **ApproveItemRequest(ClientRuntimeContext context, string listId, string itemId, string url, string version, string approvalId, string comments)** | void |  |
| **CancelItemRequest(ClientRuntimeContext context, string listId, string itemId, string url, string version, string approvalId)** | void |  |
| **CreateItemRequest(ClientRuntimeContext context, [ApprovalsCreateRequestParameters](#approvalscreaterequestparameters-class) creationInfo)** | ClientResult<string> |  |
| **Disable(ClientRuntimeContext context, string listId, string viewId, bool resetAll)** | void |  |
| **DisableNotifications(ClientRuntimeContext context, string listId)** | void |  |
| **Enable(ClientRuntimeContext context, string listId, bool addFieldsToDefaultView, string extraViewToEnable)** | void |  |
| **EnableNotifications(ClientRuntimeContext context, string listId)** | void |  |
| **GetItemRequest(ClientRuntimeContext context, string listId, string itemId, string url, string version)** | [ApprovalRequest](#approvalrequest-class) |  |
| **GetProperties(ClientRuntimeContext context, string listId)** | ClientResult<[ApprovalsProperties](#approvalsproperties-class)> |  |
| **RejectItemRequest(ClientRuntimeContext context, string listId, string itemId, string url, string version, string approvalId, string comments)** | void |  |
| **SetProperties(ClientRuntimeContext context, string listId, [ApprovalsProperties](#approvalsproperties-class) properties)** | void |  |
## ApprovalsCreateRequestParameters Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **approvers** | string |  |
| **awaitAll** | bool |  |
| **details** | string |  |
| **itemId** | string |  |
| **itemUrlType** | [ListItemUrlType](#listitemurltype-enum) |  |
| **listId** | string |  |
| **markDocAsFinal** | bool |  |
| **title** | string |  |
| **url** | string |  |
| **version** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ApprovalsManager Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **OnRequestUpdated(ClientRuntimeContext context)** | void |  |
## ApprovalsProperties Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ApproversAwaitAll** | bool |  |
| **ApproversAwaitAllFixed** | bool |  |
| **ApproversFixed** | bool |  |
| **ApproverSourceType** | [ApproverSource](#approversource-enum) |  |
| **ApproverSourceValue** | string |  |
| **NotificationsEnabled** | bool |  |
| **ProvisioningError** | string |  |
| **ProvisioningStatus** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ApproverSource Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **UserList** |  |
| **Field** |  |
## AppSettingsInTeams Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DesktopSettings** | [DesktopSettings](#desktopsettings-class) |  |
| **MobileSettings** | [MobileSettings](#mobilesettings-class) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AppSiteContext Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **SiteUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AppSiteContextUtility Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetAppSiteContextCollection(ClientRuntimeContext context)** | IList<[AppSiteContext](#appsitecontext-class)> |  |
## AppStatus Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **InvalidStatus** |  |
| **Installing** |  |
| **Canceling** |  |
| **Uninstalling** |  |
| **Installed** |  |
| **Upgrading** |  |
| **Initialized** |  |
| **UpgradeCanceling** |  |
| **Disabling** |  |
| **Disabled** |  |
| **SecretRolling** |  |
| **Recycling** |  |
| **Recycled** |  |
| **Restoring** |  |
| **RestoreCanceling** |  |
## AppTile Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AppId** | Guid |  |
| **AppPrincipalId** | string |  |
| **AppSource** | [AppSource](#appsource-enum) |  |
| **AppStatus** | [AppStatus](#appstatus-enum) |  |
| **AppType** | [AppType](#apptype-enum) |  |
| **AssetId** | string |  |
| **BaseTemplate** | [ListTemplateType](#listtemplatetype-enum) |  |
| **ChildCount** | int |  |
| **ContentMarket** | string |  |
| **CustomSettingsUrl** | string |  |
| **Description** | string |  |
| **IsCorporateCatalogSite** | bool |  |
| **LastModified** | string |  |
| **LastModifiedDate** | DateTime |  |
| **ProductId** | Guid |  |
| **Target** | string |  |
| **Thumbnail** | string |  |
| **Title** | string |  |
| **Version** | string |  |
| **VersionCount** | long |  |
| **VersionSize** | long |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **AppTile(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## AppTileCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[AppTile](#apptile-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [AppTile](#apptile-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **AppTileCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## AppTileProperties Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetAppProperties(ClientRuntimeContext context, Guid appId, [AppType](#apptype-enum) appType, Guid productId, [AppSource](#appsource-enum) appSource, string assetId, string contentMarket, bool isTenantApp)** | ClientResult<[AppProperties](#appproperties-class)> |  |
## AppTilePropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AppId** | string |  |
| **AppPrincipalId** | string |  |
| **AppSource** | string |  |
| **AppStatus** | string |  |
| **AppType** | string |  |
| **AssetId** | string |  |
| **BaseTemplate** | string |  |
| **ChildCount** | string |  |
| **ContentMarket** | string |  |
| **CustomSettingsUrl** | string |  |
| **Description** | string |  |
| **IsCorporateCatalogSite** | string |  |
| **LastModified** | string |  |
| **LastModifiedDate** | string |  |
| **ProductId** | string |  |
| **Target** | string |  |
| **Thumbnail** | string |  |
| **Title** | string |  |
| **Version** | string |  |
| **VersionCount** | string |  |
| **VersionSize** | string |  |
## AppType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Doclib** |  |
| **List** |  |
| **Tenant** |  |
| **Instance** |  |
| **Feature** |  |
| **CommonList** |  |
## AppViewCreationInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AppId** | Guid |  |
| **IsPrivate** | bool |  |
| **Title** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ArchiveStatus Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Hydrating** |  |
| **Archiving** |  |
| **Archived** |  |
## AsyncReadJobInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CurrentChangeToken** | string |  |
| **JobId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AsyncReadOptions Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **IncludeDirectDescendantsOnly** | bool |  |
| **IncludeExtendedMetadata** | bool |  |
| **IncludePermission** | bool |  |
| **IncludeSecurity** | bool |  |
| **IncludeVersions** | bool |  |
| **StartChangeToken** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## Attachment Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FileName** | string |  |
| **FileNameAsPath** | [ResourcePath](#resourcepath-class) |  |
| **ServerRelativePath** | [ResourcePath](#resourcepath-class) |  |
| **ServerRelativeUrl** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **Attachment(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **DeleteObject()** | void |  |
| **RecycleObject()** | void |  |
## AttachmentCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[Attachment](#attachment-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [Attachment](#attachment-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **AttachmentCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Add([AttachmentCreationInformation](#attachmentcreationinformation-class) parameters)** | [Attachment](#attachment-class) |  |
| **AddUsingPath([ResourcePath](#resourcepath-class) filename, Stream contentStream)** | [Attachment](#attachment-class) |  |
| **GetByFileName(string fileName)** | [Attachment](#attachment-class) |  |
| **GetByFileNameAsPath([ResourcePath](#resourcepath-class) fileName)** | [Attachment](#attachment-class) |  |
## AttachmentCreationInformation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ContentStream** | Stream |  |
| **FileName** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AttachmentPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **FileName** | string |  |
| **FileNameAsPath** | string |  |
| **ServerRelativePath** | string |  |
| **ServerRelativeUrl** | string |  |
## Audience Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Email** | string |  |
| **Id** | Guid |  |
| **Title** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## Audit Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AuditFlags** | [AuditMaskType](#auditmasktype-enum) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **Audit(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Update()** | void |  |
## AuditMaskType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **CheckOut** |  |
| **CheckIn** |  |
| **View** |  |
| **ObjectDelete** |  |
| **Update** |  |
| **ProfileChange** |  |
| **ChildDelete** |  |
| **SchemaChange** |  |
| **SecurityChange** |  |
| **Undelete** |  |
| **Workflow** |  |
| **Copy** |  |
| **Move** |  |
| **Search** |  |
| **All** |  |
## AuditPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AuditFlags** | string |  |
## AutoLabellingWorkInformation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **RoutingHint** | string |  |
| **ScaleUnitId** | Guid |  |
| **Watermark** | string |  |
| **WorkItemType** | [SensitivityLabelWorkItemType](#sensitivitylabelworkitemtype-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## BasePermissions Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **High** | uint |  |
| **Low** | uint |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Clear([PermissionKind](#permissionkind-enum) perm)** | void |  |
| **ClearAll()** | void |  |
| **Equals(Object obj)** | bool |  |
| **GetHashCode()** | int |  |
| **Has([PermissionKind](#permissionkind-enum) perm)** | bool |  |
| **HasPermissions(uint high, uint low)** | bool |  |
| **Set([PermissionKind](#permissionkind-enum) perm)** | void |  |
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## BaseRequestParams Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Top** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## BaseType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **GenericList** |  |
| **DocumentLibrary** |  |
| **Unused** |  |
| **DiscussionBoard** |  |
| **Survey** |  |
| **Issue** |  |
| **None** |  |
## BrandCenter Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **BrandCenter(ClientRuntimeContext context)** |  |
| **BrandCenter(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **AddSiteTheme([ThemeData](#themedata-class) themeData)** | ClientResult<[ThemeData](#themedata-class)> |  |
| **AddTenantTheme([ThemeData](#themedata-class) themeData)** | ClientResult<[ThemeData](#themedata-class)> |  |
| **Configuration()** | ClientResult<[BrandCenterConfiguration](#brandcenterconfiguration-class)> |  |
| **CurrentBrandingConfiguration()** | ClientResult<[BrandCenterConfiguration](#brandcenterconfiguration-class)> |  |
| **DeleteSiteTheme(int themeId)** | void |  |
| **DeleteTenantTheme(int themeId)** | void |  |
| **EnableBrandCenterPublicCdn()** | void |  |
| **EnsureBrandColorsListFeature()** | ClientResult<[OrgAssets](#orgassets-class)> |  |
| **EnsureBrandFontsLibraryFeature()** | ClientResult<[OrgAssets](#orgassets-class)> |  |
| **EnsureOrgSkillsLibrary()** | ClientResult<[OrgAssets](#orgassets-class)> |  |
| **GetSiteThemeById(int id)** | ClientResult<[ThemeData](#themedata-class)> |  |
| **GetSiteThemes()** | ClientResult<[SiteThemes](#sitethemes-class)> |  |
| **GetTenantThemeById(int id)** | ClientResult<[ThemeData](#themedata-class)> |  |
| **GetTenantThemeByName(string name)** | ClientResult<[ThemeData](#themedata-class)> |  |
| **GetTenantThemeByNameXgeoUtil(string name)** | ClientResult<[ThemeData](#themedata-class)> |  |
| **GetTenantThemes()** | ClientResult<[TenantThemes](#tenantthemes-class)> |  |
| **GetTenantThemesXgeoUtil()** | ClientResult<[TenantThemes](#tenantthemes-class)> |  |
| **OrgAssets()** | ClientResult<[OrgAssets](#orgassets-class)> |  |
| **OrgAssetsWithCacheFlag(bool shouldUseCache)** | ClientResult<[OrgAssets](#orgassets-class)> |  |
| **RemoveBrandFontFileLocal(string fileName)** | void |  |
| **SetWebTheme(string name, string webUrl)** | ClientResult<string> |  |
| **UpdateSiteTheme([ThemeData](#themedata-class) themeData)** | ClientResult<[ThemeData](#themedata-class)> |  |
| **UpdateTenantTheme([ThemeData](#themedata-class) themeData)** | ClientResult<[ThemeData](#themedata-class)> |  |
| **ValidateSiteThemeName(string name)** | ClientResult<bool> |  |
| **ValidateTenantThemeName(string name)** | ClientResult<bool> |  |
## BrandCenterConfiguration Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **BrandColorsListId** | Guid |  |
| **BrandColorsListUrl** | [ResourcePath](#resourcepath-class) |  |
| **BrandFontLibraryId** | Guid |  |
| **BrandFontLibraryUrl** | [ResourcePath](#resourcepath-class) |  |
| **IsBrandCenterSiteFeatureEnabled** | bool |  |
| **IsPublicCdnEnabled** | bool |  |
| **OrgAssets** | [OrgAssets](#orgassets-class) |  |
| **OrgSkillsLibraryId** | Guid |  |
| **OrgSkillsLibraryUrl** | [ResourcePath](#resourcepath-class) |  |
| **SiteId** | Guid |  |
| **SiteUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## BrandFontFileDeleteResult Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **GeoLocation** | string |  |
| **Message** | string |  |
| **Status** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## Broker Class

Namespace: Microsoft.SharePoint.Client



## BrowserFileHandling Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Permissive** |  |
| **Strict** |  |
## BUSettingsConfigurationController Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **AddTemplateManagerUsers([Web](#web-class) web, IList<[ConfiguredUserInfo](#configureduserinfo-class)> usersInfo)** | IList<[ConfiguredUserInfo](#configureduserinfo-class)> |  |
| **AddWorkspaceMembers([Web](#web-class) web, IList<[ConfiguredUserInfo](#configureduserinfo-class)> usersInfo)** | IList<[ConfiguredUserInfo](#configureduserinfo-class)> |  |
| **AddWorkspaceOwners([Web](#web-class) web, IList<[ConfiguredUserInfo](#configureduserinfo-class)> usersInfo)** | IList<[ConfiguredUserInfo](#configureduserinfo-class)> |  |
| **CreateWorkflowConfiguration([Web](#web-class) web, [WorkflowConfigurationCreateRequest](#workflowconfigurationcreaterequest-class) configuration)** | ClientResult<[WorkflowConfigurationResponse](#workflowconfigurationresponse-class)> |  |
| **DeleteWorkflowConfiguration([Web](#web-class) web, int ConfigurationID)** | void |  |
| **EditWorkflowConfiguration([Web](#web-class) web, [WorkflowConfigurationEditRequest](#workflowconfigurationeditrequest-class) configuration)** | ClientResult<[WorkflowConfigurationResponse](#workflowconfigurationresponse-class)> |  |
| **GetTemplateManagerUsers([Web](#web-class) web)** | IList<[ConfiguredUserInfo](#configureduserinfo-class)> |  |
| **GetWorkflowConfigurations([Web](#web-class) web, [WorkflowConfigurationSearchFilters](#workflowconfigurationsearchfilters-class) filters)** | IList<[WorkflowConfigurationResponse](#workflowconfigurationresponse-class)> |  |
| **GetWorkspaceMembers([Web](#web-class) web)** | IList<[ConfiguredUserInfo](#configureduserinfo-class)> |  |
| **GetWorkspaceOwners([Web](#web-class) web)** | IList<[ConfiguredUserInfo](#configureduserinfo-class)> |  |
| **ProvisionTemplateManagerGroup([Web](#web-class) web)** | void |  |
| **ProvisionWorkspaceMemberGroup([Web](#web-class) web)** | void |  |
| **ProvisionWorkspaceOwnerGroup([Web](#web-class) web)** | void |  |
| **RemoveTemplateManagerUsers([Web](#web-class) web, IList<[ConfiguredUserInfo](#configureduserinfo-class)> usersInfo)** | IList<[ConfiguredUserInfo](#configureduserinfo-class)> |  |
| **RemoveWorkspaceMembers([Web](#web-class) web, IList<[ConfiguredUserInfo](#configureduserinfo-class)> usersInfo)** | IList<[ConfiguredUserInfo](#configureduserinfo-class)> |  |
| **RemoveWorkspaceOwners([Web](#web-class) web, IList<[ConfiguredUserInfo](#configureduserinfo-class)> usersInfo)** | IList<[ConfiguredUserInfo](#configureduserinfo-class)> |  |
## CAAEFieldElement Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Id** | string |  |
| **Version** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CAAESnippetElement Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Id** | string |  |
| **Version** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CAFieldValue Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DataType** | string |  |
| **Id** | string |  |
| **Name** | string |  |
| **Value** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CalendarType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Gregorian** |  |
| **Japan** |  |
| **Taiwan** |  |
| **Korea** |  |
| **Hijri** |  |
| **Thai** |  |
| **Hebrew** |  |
| **GregorianMEFrench** |  |
| **GregorianArabic** |  |
| **GregorianXLITEnglish** |  |
| **GregorianXLITFrench** |  |
| **KoreaJapanLunar** |  |
| **ChineseLunar** |  |
| **SakaEra** |  |
| **UmAlQura** |  |
## CamlQuery Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AllowIncrementalResults** | bool |  |
| **DatesInUtc** | bool |  |
| **FolderServerRelativePath** | [ResourcePath](#resourcepath-class) |  |
| **FolderServerRelativeUrl** | string |  |
| **ListItemCollectionPosition** | [ListItemCollectionPosition](#listitemcollectionposition-class) |  |
| **ViewXml** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **CreateAllFoldersQuery()** | [CamlQuery](#camlquery-class) |  |
| **CreateAllItemsQuery()** | [CamlQuery](#camlquery-class) |  |
| **CreateAllItemsQuery(int rowLimit, string[] viewFields)** | [CamlQuery](#camlquery-class) |  |
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CampaignCommunicationEntity Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **campaignId** | string |  |
| **channels** | IList<string> |  |
| **communicationId** | string |  |
| **createdBy** | [CampaignUserInfo](#campaignuserinfo-class) |  |
| **lastEditedDateTime** | DateTime |  |
| **page** | string |  |
| **publishingDateTime** | DateTime |  |
| **state** | string |  |
| **title** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CampaignEntity Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **campaignId** | string |  |
| **channels** | IList<string> |  |
| **contributors** | IList<[CampaignUserInfo](#campaignuserinfo-class)> |  |
| **description** | string |  |
| **endDate** | DateTime |  |
| **objectives** | IList<string> |  |
| **owner** | [CampaignUserInfo](#campaignuserinfo-class) |  |
| **startDate** | DateTime |  |
| **status** | string |  |
| **tags** | IList<string> |  |
| **title** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CampaignSummary Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **campaignId** | string |  |
| **endDate** | DateTime |  |
| **owner** | [CampaignUserInfo](#campaignuserinfo-class) |  |
| **startDate** | DateTime |  |
| **status** | string |  |
| **tags** | IList<string> |  |
| **title** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CampaignUserInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **email** | string |  |
| **id** | int |  |
| **isExternal** | bool |  |
| **loginName** | string |  |
| **name** | string |  |
| **principalType** | [PrincipalType](#principaltype-enum) |  |
| **userId** | [UserIdInfo](#useridinfo-class) |  |
| **userPrincipalName** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## Change Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ChangeToken** | [ChangeToken](#changetoken-class) |  |
| **ChangeType** | [ChangeType](#changetype-enum) |  |
| **RelativeTime** | string |  |
| **SiteId** | Guid |  |
| **Time** | DateTime |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **Change(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ChangeAlert Class

Namespace: Microsoft.SharePoint.Client

Base class: [Change](#change-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **AlertId** | Guid |  |
| **WebId** | Guid |  |
| **ChangeToken** | [ChangeToken](#changetoken-class) |  |
| **ChangeType** | [ChangeType](#changetype-enum) |  |
| **RelativeTime** | string |  |
| **SiteId** | Guid |  |
| **Time** | DateTime |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ChangeAlert(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ChangeAlertPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AlertId** | string |  |
| **WebId** | string |  |
## ChangeAppConsentPrincipal Class

Namespace: Microsoft.SharePoint.Client

Base class: [Change](#change-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **AppConsentPrincipalId** | int |  |
| **ChangeToken** | [ChangeToken](#changetoken-class) |  |
| **ChangeType** | [ChangeType](#changetype-enum) |  |
| **RelativeTime** | string |  |
| **SiteId** | Guid |  |
| **Time** | DateTime |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ChangeAppConsentPrincipal(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ChangeAppConsentPrincipalPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AppConsentPrincipalId** | string |  |
## ChangeCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[Change](#change-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **HasMoreChanges** | bool |  |
| **LastChangeToken** | [ChangeToken](#changetoken-class) |  |
| **Item** | [Change](#change-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ChangeCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ChangeCollectionPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **HasMoreChanges** | string |  |
| **LastChangeToken** | string |  |
## ChangeContentType Class

Namespace: Microsoft.SharePoint.Client

Base class: [Change](#change-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **ContentTypeId** | [ContentTypeId](#contenttypeid-class) |  |
| **WebId** | Guid |  |
| **ChangeToken** | [ChangeToken](#changetoken-class) |  |
| **ChangeType** | [ChangeType](#changetype-enum) |  |
| **RelativeTime** | string |  |
| **SiteId** | Guid |  |
| **Time** | DateTime |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ChangeContentType(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ChangeContentTypePropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **ContentTypeId** | string |  |
| **WebId** | string |  |
## ChangeField Class

Namespace: Microsoft.SharePoint.Client

Base class: [Change](#change-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **FieldId** | Guid |  |
| **WebId** | Guid |  |
| **ChangeToken** | [ChangeToken](#changetoken-class) |  |
| **ChangeType** | [ChangeType](#changetype-enum) |  |
| **RelativeTime** | string |  |
| **SiteId** | Guid |  |
| **Time** | DateTime |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ChangeField(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ChangeFieldPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **FieldId** | string |  |
| **WebId** | string |  |
## ChangeFile Class

Namespace: Microsoft.SharePoint.Client

Base class: [Change](#change-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **UniqueId** | Guid |  |
| **WebId** | Guid |  |
| **ChangeToken** | [ChangeToken](#changetoken-class) |  |
| **ChangeType** | [ChangeType](#changetype-enum) |  |
| **RelativeTime** | string |  |
| **SiteId** | Guid |  |
| **Time** | DateTime |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ChangeFile(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ChangeFilePropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **UniqueId** | string |  |
| **WebId** | string |  |
## ChangeFolder Class

Namespace: Microsoft.SharePoint.Client

Base class: [Change](#change-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **IsRecycleBinOperation** | bool |  |
| **UniqueId** | Guid |  |
| **WebId** | Guid |  |
| **ChangeToken** | [ChangeToken](#changetoken-class) |  |
| **ChangeType** | [ChangeType](#changetype-enum) |  |
| **RelativeTime** | string |  |
| **SiteId** | Guid |  |
| **Time** | DateTime |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ChangeFolder(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ChangeFolderPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **IsRecycleBinOperation** | string |  |
| **UniqueId** | string |  |
| **WebId** | string |  |
## ChangeGroup Class

Namespace: Microsoft.SharePoint.Client

Base class: [Change](#change-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **GroupId** | int |  |
| **ChangeToken** | [ChangeToken](#changetoken-class) |  |
| **ChangeType** | [ChangeType](#changetype-enum) |  |
| **RelativeTime** | string |  |
| **SiteId** | Guid |  |
| **Time** | DateTime |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ChangeGroup(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ChangeGroupPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **GroupId** | string |  |
## ChangeItem Class

Namespace: Microsoft.SharePoint.Client

Base class: [Change](#change-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **ActivityType** | [SPChangeActivityType](#spchangeactivitytype-enum) |  |
| **ContentTypeId** | [ContentTypeId](#contenttypeid-class) |  |
| **Editor** | string |  |
| **EditorEmailHint** | string |  |
| **EditorLoginName** | string |  |
| **FileSystemObjectType** | [FileSystemObjectType](#filesystemobjecttype-enum) |  |
| **FileType** | string |  |
| **Hashtag** | string |  |
| **Hidden** | bool |  |
| **ItemId** | int |  |
| **IsRecycleBinOperation** | bool |  |
| **ListId** | Guid |  |
| **ListTemplate** | [ListTemplateType](#listtemplatetype-enum) |  |
| **ListTitle** | string |  |
| **MoveWasForRecycle** | bool |  |
| **MoveWasForRestore** | bool |  |
| **ServerRelativeUrl** | string |  |
| **SharedByUser** | [SharedWithUser](#sharedwithuser-class) |  |
| **SharedWithUsers** | [SharedWithUserCollection](#sharedwithusercollection-class) |  |
| **Title** | string |  |
| **UniqueId** | Guid |  |
| **WebId** | Guid |  |
| **ChangeToken** | [ChangeToken](#changetoken-class) |  |
| **ChangeType** | [ChangeType](#changetype-enum) |  |
| **RelativeTime** | string |  |
| **SiteId** | Guid |  |
| **Time** | DateTime |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ChangeItem(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ChangeItemPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **ActivityType** | string |  |
| **ContentTypeId** | string |  |
| **Editor** | string |  |
| **EditorEmailHint** | string |  |
| **EditorLoginName** | string |  |
| **FileSystemObjectType** | string |  |
| **FileType** | string |  |
| **Hashtag** | string |  |
| **Hidden** | string |  |
| **ItemId** | string |  |
| **IsRecycleBinOperation** | string |  |
| **ListId** | string |  |
| **ListTemplate** | string |  |
| **ListTitle** | string |  |
| **MoveWasForRecycle** | string |  |
| **MoveWasForRestore** | string |  |
| **ServerRelativeUrl** | string |  |
| **SharedByUser** | string |  |
| **SharedWithUsers** | string |  |
| **Title** | string |  |
| **UniqueId** | string |  |
| **WebId** | string |  |
## ChangeList Class

Namespace: Microsoft.SharePoint.Client

Base class: [Change](#change-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **BaseTemplate** | [ListTemplateType](#listtemplatetype-enum) |  |
| **Creator** | [User](#user-class) |  |
| **Editor** | string |  |
| **Hidden** | bool |  |
| **ListId** | Guid |  |
| **IsRecycleBinOperation** | bool |  |
| **RootFolderUrl** | string |  |
| **Title** | string |  |
| **WebId** | Guid |  |
| **ChangeToken** | [ChangeToken](#changetoken-class) |  |
| **ChangeType** | [ChangeType](#changetype-enum) |  |
| **RelativeTime** | string |  |
| **SiteId** | Guid |  |
| **Time** | DateTime |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ChangeList(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ChangeListObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Creator** | string |  |
## ChangeListPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **BaseTemplate** | string |  |
| **Editor** | string |  |
| **Hidden** | string |  |
| **ListId** | string |  |
| **IsRecycleBinOperation** | string |  |
| **RootFolderUrl** | string |  |
| **Title** | string |  |
| **WebId** | string |  |
## ChangeLogItemQuery Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ChangeToken** | string |  |
| **Contains** | string |  |
| **Query** | string |  |
| **QueryOptions** | string |  |
| **RowLimit** | string |  |
| **ViewFields** | string |  |
| **ViewName** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ChangePropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **ChangeToken** | string |  |
| **ChangeType** | string |  |
| **RelativeTime** | string |  |
| **SiteId** | string |  |
| **Time** | string |  |
## ChangeQuery Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Activity** | bool |  |
| **Add** | bool |  |
| **Alert** | bool |  |
| **AppConsentPrincipal** | bool |  |
| **ChangeTokenEnd** | [ChangeToken](#changetoken-class) |  |
| **ChangeTokenStart** | [ChangeToken](#changetoken-class) |  |
| **ContentType** | bool |  |
| **DeleteObject** | bool |  |
| **FetchLimit** | long |  |
| **Field** | bool |  |
| **File** | bool |  |
| **Folder** | bool |  |
| **Group** | bool |  |
| **GroupMembershipAdd** | bool |  |
| **GroupMembershipDelete** | bool |  |
| **IgnoreStartTokenNotFoundError** | bool |  |
| **Item** | bool |  |
| **LatestFirst** | bool |  |
| **List** | bool |  |
| **Move** | bool |  |
| **Navigation** | bool |  |
| **RecursiveAll** | bool |  |
| **Rename** | bool |  |
| **RequireSecurityTrim** | bool |  |
| **Restore** | bool |  |
| **RoleAssignmentAdd** | bool |  |
| **RoleAssignmentDelete** | bool |  |
| **RoleDefinitionAdd** | bool |  |
| **RoleDefinitionDelete** | bool |  |
| **RoleDefinitionUpdate** | bool |  |
| **SecurityPolicy** | bool |  |
| **Site** | bool |  |
| **SystemUpdate** | bool |  |
| **Update** | bool |  |
| **User** | bool |  |
| **View** | bool |  |
| **Web** | bool |  |
| **TypeId** | string |  |
### Constructors

| Name | Summary |
|---|---|
| **ChangeQuery(bool allChangeObjectTypes, bool allChangeTypes)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ChangeSite Class

Namespace: Microsoft.SharePoint.Client

Base class: [Change](#change-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **ChangeToken** | [ChangeToken](#changetoken-class) |  |
| **ChangeType** | [ChangeType](#changetype-enum) |  |
| **RelativeTime** | string |  |
| **SiteId** | Guid |  |
| **Time** | DateTime |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ChangeSite(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ChangeToken Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **StringValue** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ChangeType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **NoChange** |  |
| **Add** |  |
| **Update** |  |
| **DeleteObject** |  |
| **Rename** |  |
| **MoveAway** |  |
| **MoveInto** |  |
| **Restore** |  |
| **RoleAdd** |  |
| **RoleDelete** |  |
| **RoleUpdate** |  |
| **AssignmentAdd** |  |
| **AssignmentDelete** |  |
| **MemberAdd** |  |
| **MemberDelete** |  |
| **SystemUpdate** |  |
| **Navigation** |  |
| **ScopeAdd** |  |
| **ScopeDelete** |  |
| **ListContentTypeAdd** |  |
| **ListContentTypeDelete** |  |
| **Dirty** |  |
| **Activity** |  |
## ChangeUser Class

Namespace: Microsoft.SharePoint.Client

Base class: [Change](#change-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **Activate** | bool |  |
| **UserId** | int |  |
| **ChangeToken** | [ChangeToken](#changetoken-class) |  |
| **ChangeType** | [ChangeType](#changetype-enum) |  |
| **RelativeTime** | string |  |
| **SiteId** | Guid |  |
| **Time** | DateTime |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ChangeUser(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ChangeUserPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Activate** | string |  |
| **UserId** | string |  |
## ChangeView Class

Namespace: Microsoft.SharePoint.Client

Base class: [Change](#change-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **ViewId** | Guid |  |
| **ListId** | Guid |  |
| **WebId** | Guid |  |
| **ChangeToken** | [ChangeToken](#changetoken-class) |  |
| **ChangeType** | [ChangeType](#changetype-enum) |  |
| **RelativeTime** | string |  |
| **SiteId** | Guid |  |
| **Time** | DateTime |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ChangeView(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ChangeViewPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **ViewId** | string |  |
| **ListId** | string |  |
| **WebId** | string |  |
## ChangeWeb Class

Namespace: Microsoft.SharePoint.Client

Base class: [Change](#change-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **WebId** | Guid |  |
| **ChangeToken** | [ChangeToken](#changetoken-class) |  |
| **ChangeType** | [ChangeType](#changetype-enum) |  |
| **RelativeTime** | string |  |
| **SiteId** | Guid |  |
| **Time** | DateTime |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ChangeWeb(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ChangeWebPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **WebId** | string |  |
## ChannelCapabilities Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **HasOwningTeamAccess** | bool |  |
| **IndirectB2BCollabMode** | [SPIndirectB2BCollabMode](#spindirectb2bcollabmode-enum) |  |
| **IsB2BCollabEnabled** | bool |  |
| **IsB2BDirectConnectEnabled** | bool |  |
| **IsNextGenerationChannel** | bool |  |
| **SiteMembershipIndicator** | [SPSiteMembershipIndicator](#spsitemembershipindicator-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CheckedOutFile Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CheckedOutBy** | [User](#user-class) |  |
| **CheckedOutById** | int |  |
| **ServerRelativePath** | [ResourcePath](#resourcepath-class) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **CheckedOutFile(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **TakeOverCheckOut()** | void |  |
## CheckedOutFileCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[CheckedOutFile](#checkedoutfile-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [CheckedOutFile](#checkedoutfile-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **CheckedOutFileCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetByPath([ResourcePath](#resourcepath-class) path)** | [CheckedOutFile](#checkedoutfile-class) |  |
## CheckedOutFileObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **CheckedOutBy** | string |  |
## CheckedOutFilePropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **CheckedOutById** | string |  |
| **ServerRelativePath** | string |  |
## CheckinType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **MinorCheckIn** |  |
| **MajorCheckIn** |  |
| **OverwriteCheckIn** |  |
## CheckOutType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Online** |  |
| **Offline** |  |
| **None** |  |
## ChoiceFormatType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Dropdown** |  |
| **RadioButtons** |  |
## ClassificationResult Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ConfidenceScore** | double |  |
| **ContentTypeId** | string |  |
| **ContentTypeName** | string |  |
| **Error** | string |  |
| **Metas** | IDictionary<string, string> |  |
| **ModelId** | string |  |
| **ModelVersion** | string |  |
| **RetentionLabelFlags** | int |  |
| **RetentionLabelName** | string |  |
| **RetryCount** | int |  |
| **SensitivityLabel** | string |  |
| **TableMetas** | IDictionary<string, string> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ClientContext Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientRuntimeContext



### Properties

| Name | Type | Summary |
|---|---|---|
| **Web** | [Web](#web-class) |  |
| **Site** | [Site](#site-class) |  |
| **RequestResources** | [RequestResources](#requestresources-class) |  |
| **RequestResourceHeaderValue** | string |  |
| **ServerVersion** | Version |  |
| **NamespaceManager** | XmlNamespaceManager |  |
| **NextSequenceId** | long |  |
| **ServiceRelativeUrl** | string |  |
| **Url** | string |  |
| **ApplicationName** | string |  |
| **ClientTag** | string |  |
| **DisableReturnValueCache** | bool |  |
| **ValidateOnClient** | bool |  |
| **Credentials** | ICredentials |  |
| **WebRequestExecutorFactory** | WebRequestExecutorFactory |  |
| **PendingRequest** | ClientRequest |  |
| **HasPendingRequest** | bool |  |
| **ProcessingResponse** | bool |  |
| **Tag** | Object |  |
| **RequestTimeout** | int |  |
| **StaticObjects** | Dictionary<string, Object> |  |
| **ObjectPaths** | Dictionary<long, ObjectPath> |  |
| **QueryProvider** | ClientQueryProvider |  |
| **ServerSchemaVersion** | Version |  |
| **ServerLibraryVersion** | Version |  |
| **RequestSchemaVersion** | Version |  |
| **TraceCorrelationId** | string |  |
### Constructors

| Name | Summary |
|---|---|
| **ClientContext(string webFullUrl)** |  |
| **ClientContext(Uri webFullUrl)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **ExecuteQuery()** | void |  |
| **ExecuteQueryAsync()** | Task |  |
| **GetFormDigestDirect()** | [FormDigestInfo](#formdigestinfo-class) |  |
## CoAuthConfiguration Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **SourceSessionId** | Guid |  |
| **UpdateDate** | DateTime |  |
| **UpdateReason** | [CoAuthConnectivityUpdateReason](#coauthconnectivityupdatereason-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CoAuthConnectivityUpdateReason Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Success** |  |
| **Failure** |  |
## ColumnTypeInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **PlaceholderId** | string |  |
| **TranslatedPlaceholderType** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CompatibilityRange Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **CompatibilityRange(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ConfigurationData Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AppSettings** | [MobileSettings](#mobilesettings-class) |  |
| **BridgeAbsolutePath** | [ResourcePath](#resourcepath-class) |  |
| **HomeSiteTitle** | string |  |
| **IsCustomizedThemeEnabled** | bool |  |
| **IsPersonalizationEnabled** | bool |  |
| **IsVivaHomeFeedReplaceFlightEnabled** | bool |  |
| **IsVivaHomeOptedOut** | bool |  |
| **NavConfig** | [HomeSiteNavConfiguration](#homesitenavconfiguration-class) |  |
| **SiteId** | Guid |  |
| **Theme** | string |  |
| **VivaExperienceType** | [VivaExperienceType](#vivaexperiencetype-enum) |  |
| **WebId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ConfiguredUserInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Email** | string |  |
| **LoginName** | string |  |
| **Name** | string |  |
| **ProfilePicUrl** | string |  |
| **UserId** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ContentAssemblyFileInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FileUrl** | string |  |
| **ServerRedirectedEmbedUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ContentAssemblyFormAnswer Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AdditionalData** | string |  |
| **Answer** | string |  |
| **ContentControlTagName** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ContentAssemblyModernTemplateColumnsMappingInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DestinationListContentTypeId** | string |  |
| **DestinationSiteContentTypeId** | string |  |
| **Placeholders** | IEnumerable<[PlaceholderV2](#placeholderv2-class)> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ContentControlInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ContentControlTagName** | string |  |
| **EndIndex** | int |  |
| **IsSingleParargaph** | bool |  |
| **ParagraphIds** | IList<string> |  |
| **StartIndex** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ContentSolution Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Templates** | [TemplateAPI](#templateapi-class) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ContentSolution(ClientRuntimeContext context)** |  |
| **ContentSolution(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ContentSolutionObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Templates** | string |  |
## ContentType Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ClientFormCustomFormatter** | string |  |
| **Description** | string |  |
| **DescriptionResource** | [UserResource](#userresource-class) |  |
| **DisplayFormClientSideComponentId** | string |  |
| **DisplayFormClientSideComponentProperties** | string |  |
| **DisplayFormTarget** | [UrlTarget](#urltarget-enum) |  |
| **DisplayFormTemplateName** | string |  |
| **DisplayFormUrl** | string |  |
| **DocumentTemplate** | string |  |
| **DocumentTemplateUrl** | string |  |
| **EditFormClientSideComponentId** | string |  |
| **EditFormClientSideComponentProperties** | string |  |
| **EditFormTarget** | [UrlTarget](#urltarget-enum) |  |
| **EditFormTemplateName** | string |  |
| **EditFormUrl** | string |  |
| **FieldLinks** | [FieldLinkCollection](#fieldlinkcollection-class) |  |
| **Fields** | [FieldCollection](#fieldcollection-class) |  |
| **Group** | string |  |
| **Hidden** | bool |  |
| **Id** | [ContentTypeId](#contenttypeid-class) |  |
| **JSLink** | string |  |
| **MobileDisplayFormUrl** | string |  |
| **MobileEditFormUrl** | string |  |
| **MobileNewFormUrl** | string |  |
| **Name** | string |  |
| **NameResource** | [UserResource](#userresource-class) |  |
| **NewFormClientSideComponentId** | string |  |
| **NewFormClientSideComponentProperties** | string |  |
| **NewFormTarget** | [UrlTarget](#urltarget-enum) |  |
| **NewFormTemplateName** | string |  |
| **NewFormUrl** | string |  |
| **Parent** | [ContentType](#contenttype-class) |  |
| **ReadOnly** | bool |  |
| **SchemaXml** | string |  |
| **SchemaXmlWithResourceTokens** | string |  |
| **Scope** | string |  |
| **Sealed** | bool |  |
| **StringId** | string |  |
| **WorkflowAssociations** | [WorkflowAssociationCollection](#workflowassociationcollection-class) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ContentType(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **DeleteObject()** | void |  |
| **Update(bool updateChildren)** | void |  |
## ContentTypeCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[ContentType](#contenttype-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [ContentType](#contenttype-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ContentTypeCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Add([ContentTypeCreationInformation](#contenttypecreationinformation-class) parameters)** | [ContentType](#contenttype-class) |  |
| **AddExistingContentType([ContentType](#contenttype-class) contentType)** | [ContentType](#contenttype-class) |  |
| **GetById(string contentTypeId)** | [ContentType](#contenttype-class) |  |
## ContentTypeCreationInformation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Description** | string |  |
| **Group** | string |  |
| **Id** | string |  |
| **Name** | string |  |
| **ParentContentType** | [ContentType](#contenttype-class) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ContentTypeId Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **StringValue** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **ToString()** | string |  |
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ContentTypeObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **DescriptionResource** | string |  |
| **FieldLinks** | string |  |
| **Fields** | string |  |
| **NameResource** | string |  |
| **Parent** | string |  |
| **WorkflowAssociations** | string |  |
## ContentTypePropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **ClientFormCustomFormatter** | string |  |
| **Description** | string |  |
| **DisplayFormClientSideComponentId** | string |  |
| **DisplayFormClientSideComponentProperties** | string |  |
| **DisplayFormTarget** | string |  |
| **DisplayFormTemplateName** | string |  |
| **DisplayFormUrl** | string |  |
| **DocumentTemplate** | string |  |
| **DocumentTemplateUrl** | string |  |
| **EditFormClientSideComponentId** | string |  |
| **EditFormClientSideComponentProperties** | string |  |
| **EditFormTarget** | string |  |
| **EditFormTemplateName** | string |  |
| **EditFormUrl** | string |  |
| **Group** | string |  |
| **Hidden** | string |  |
| **Id** | string |  |
| **JSLink** | string |  |
| **MobileDisplayFormUrl** | string |  |
| **MobileEditFormUrl** | string |  |
| **MobileNewFormUrl** | string |  |
| **Name** | string |  |
| **NewFormClientSideComponentId** | string |  |
| **NewFormClientSideComponentProperties** | string |  |
| **NewFormTarget** | string |  |
| **NewFormTemplateName** | string |  |
| **NewFormUrl** | string |  |
| **ReadOnly** | string |  |
| **SchemaXml** | string |  |
| **SchemaXmlWithResourceTokens** | string |  |
| **Scope** | string |  |
| **Sealed** | string |  |
| **StringId** | string |  |
## CopyJobProgress Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **JobState** | [MigrationJobState](#migrationjobstate-enum) |  |
| **Logs** | IList<string> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CopyMigrationInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **EncryptionKey** | byte[] |  |
| **JobId** | Guid |  |
| **JobQueueUri** | string |  |
| **SourceListItemUniqueIds** | IList<Guid> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CopyMigrationOptions Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AllowSchemaMismatch** | bool |  |
| **AllowSmallerVersionLimitOnDestination** | bool |  |
| **BypassSharedLock** | bool |  |
| **ClientEtags** | string[] |  |
| **CustomizedItemName** | string[] |  |
| **ExcludeChildren** | bool |  |
| **IgnoreVersionHistory** | bool |  |
| **IncludeItemPermissions** | bool |  |
| **IsMoveMode** | bool |  |
| **MergeEmailNotifications** | bool |  |
| **MoveAndShareFileInfo** | [SPMoveAndShareFileInfo](#spmoveandsharefileinfo-class) |  |
| **MoveAndShareItems** | bool |  |
| **MoveButKeepSource** | bool |  |
| **NameConflictBehavior** | [MigrationNameConflictBehavior](#migrationnameconflictbehavior-enum) |  |
| **SameWebCopyMoveOptimization** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CopySourceInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **CopySourceInfo(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## CountByDate Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **count** | int |  |
| **date** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CreatableItemInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DocumentTemplate** | int |  |
| **FileExtension** | string |  |
| **ItemType** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CreatableItemInfoCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObjectCollection<[CreatableItemInfo](#creatableiteminfo-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **TypeId** | string |  |
| **ChildItemsName** | string |  |
| **Count** | int |  |
| **Item** | [CreatableItemInfo](#creatableiteminfo-class) |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CreatablesInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CanCreateFolders** | bool |  |
| **CanCreateItems** | bool |  |
| **CanUploadFiles** | bool |  |
| **CreatablesCollection** | [CreatableItemInfoCollection](#creatableiteminfocollection-class) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **CreatablesInfo(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## CreatablesInfoPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **CanCreateFolders** | string |  |
| **CanCreateItems** | string |  |
| **CanUploadFiles** | string |  |
| **CreatablesCollection** | string |  |
## CreateAgreementFolderInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AgreementFolderServerRelativeUrl** | string |  |
| **AgreementNumber** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CreateHVCSItemApprovalRequestParameters Class

Namespace: Microsoft.SharePoint.Client

Base class: [ApprovalsCreateRequestParameters](#approvalscreaterequestparameters-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **approvalConfig** | string |  |
| **TypeId** | string |  |
| **approvers** | string |  |
| **awaitAll** | bool |  |
| **details** | string |  |
| **itemId** | string |  |
| **itemUrlType** | [ListItemUrlType](#listitemurltype-enum) |  |
| **listId** | string |  |
| **markDocAsFinal** | bool |  |
| **title** | string |  |
| **url** | string |  |
| **version** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CreateTemplateResponse Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ServerRelativeUrl** | string |  |
| **Title** | string |  |
| **UniqueID** | string |  |
| **Url** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CurrencyInformation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DisplayString** | string |  |
| **LanguageCultureName** | string |  |
| **LCID** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CurrencyInformationCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObjectCollection<[CurrencyInformation](#currencyinformation-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **TypeId** | string |  |
| **ChildItemsName** | string |  |
| **Count** | int |  |
| **Item** | [CurrencyInformation](#currencyinformation-class) |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CurrencyList Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **CurrencyList(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetList(ClientRuntimeContext context)** | ClientResult<[CurrencyInformationCollection](#currencyinformationcollection-class)> |  |
## CustomActionElement Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ClientSideComponentId** | Guid |  |
| **ClientSideComponentProperties** | string |  |
| **CommandUIExtension** | string |  |
| **Id** | string |  |
| **EnabledScript** | string |  |
| **HostProperties** | string |  |
| **ImageUrl** | string |  |
| **Location** | string |  |
| **RegistrationId** | string |  |
| **RegistrationType** | [UserCustomActionRegistrationType](#usercustomactionregistrationtype-enum) |  |
| **RequireSiteAdministrator** | bool |  |
| **Rights** | [BasePermissions](#basepermissions-class) |  |
| **Title** | string |  |
| **UrlAction** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CustomActionElementCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObjectCollection<[CustomActionElement](#customactionelement-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **TypeId** | string |  |
| **ChildItemsName** | string |  |
| **Count** | int |  |
| **Item** | [CustomActionElement](#customactionelement-class) |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CustomerKeyInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AvailabilityKeyVault** | [CustomerKeyVaultInfo](#customerkeyvaultinfo-class) |  |
| **PrimaryKeyVault** | [CustomerKeyVaultInfo](#customerkeyvaultinfo-class) |  |
| **SecondaryKeyVault** | [CustomerKeyVaultInfo](#customerkeyvaultinfo-class) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CustomerKeyStatus Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Unregistered** |  |
| **Registering** |  |
| **Registered** |  |
| **Rolling** |  |
| **Recovering** |  |
| **UnregisteringToMMK** |  |
| **RegisteringToMMK** |  |
| **RegisteredToMMK** |  |
| **RollingMMK** |  |
## CustomerKeyStatusInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AvailabilityKeyVaultUri** | string |  |
| **PrimaryKeyVaultUri** | string |  |
| **RecoveryEnabled** | bool |  |
| **RegistrationProgress** | double |  |
| **SecondaryKeyVaultUri** | string |  |
| **Status** | [CustomerKeyStatus](#customerkeystatus-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CustomerKeyVaultInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **KeyName** | string |  |
| **KeyVersion** | Guid |  |
| **ResourceGroupName** | string |  |
| **SubscriptionId** | Guid |  |
| **Uri** | string |  |
| **VaultName** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CustomerKeyVaultKeyType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Primary** |  |
| **Secondary** |  |
| **Availability** |  |
## CustomerRecoveryKeyMode Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Standard** |  |
| **NoRecoveryKey** |  |
| **CustomerControlled** |  |
| **Blackout** |  |
## CustomizedFormsPage Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **formType** | [PageType](#pagetype-enum) |  |
| **pageId** | Guid |  |
| **Url** | string |  |
| **webpartId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CustomizedFormsPageCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObjectCollection<[CustomizedFormsPage](#customizedformspage-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **TypeId** | string |  |
| **ChildItemsName** | string |  |
| **Count** | int |  |
| **Item** | [CustomizedFormsPage](#customizedformspage-class) |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CustomizedPageStatus Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Uncustomized** |  |
| **Customized** |  |
## DashboardItem Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **WebAbsolutePath** | [ResourcePath](#resourcepath-class) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## DashboardItemInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ItemId** | int |  |
| **ListId** | Guid |  |
| **SiteId** | Guid |  |
| **WebId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## DateTimeFieldFormatType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **DateOnly** |  |
| **DateTime** |  |
## DateTimeFieldFriendlyFormatType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Unspecified** |  |
| **Disabled** |  |
| **Relative** |  |
## DesktopSettings Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **IsVivaHomeOptedOut** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## DestinationLibraryInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **LibraryId** | string |  |
| **SiteId** | string |  |
| **WebId** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## DeviationAnalysisRule Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Definition** | string |  |
| **FallbackClauses** | IList<string> |  |
| **Id** | Guid |  |
| **IsAcceptable** | bool |  |
| **Notes** | IList<string> |  |
| **RuleName** | string |  |
| **SendForApproval** | bool |  |
| **SnippetPath** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## DeviationAnalysisRulesController Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **AddDeviationAnalysisRule([Web](#web-class) web, [DeviationAnalysisRule](#deviationanalysisrule-class) deviationAnalysisRule)** | ClientResult<string> |  |
| **DeleteDeviationAnalysisRule([Web](#web-class) web, Guid ruleId, string snippetPath)** | void |  |
| **GetDeviationAnalysisRule([Web](#web-class) web, Guid Id)** | ClientResult<[DeviationAnalysisRule](#deviationanalysisrule-class)> |  |
| **GetDeviationAnalysisRulesForSnippet([Web](#web-class) web, int snippetItemId, string snippetPath)** | IList<[DeviationAnalysisRule](#deviationanalysisrule-class)> |  |
| **UpdateDeviationAnalysisRule([Web](#web-class) web, [DeviationAnalysisRule](#deviationanalysisrule-class) deviationAnalysisRule)** | void |  |
## DlpPolicyTip Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AppliedActionsText** | string |  |
| **ComplianceUrl** | string |  |
| **GeneralText** | string |  |
| **LastProcessedTime** | DateTime |  |
| **MatchedConditionDescriptions** | IEnumerable<string> |  |
| **OverrideOptions** | [RuleOverrideOptions](#ruleoverrideoptions-enum) |  |
| **TwoLetterISOLanguageName** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **DlpPolicyTip(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## DlpPolicyTipPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AppliedActionsText** | string |  |
| **ComplianceUrl** | string |  |
| **GeneralText** | string |  |
| **LastProcessedTime** | string |  |
| **MatchedConditionDescriptions** | string |  |
| **OverrideOptions** | string |  |
| **TwoLetterISOLanguageName** | string |  |
## DocumentGenerationInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AllowEncryptedTemplate** | bool |  |
| **ConditionalFieldsToBeDeleted** | IList<string> |  |
| **ContentAssemblyFormAnswers** | IList<[ContentAssemblyFormAnswer](#contentassemblyformanswer-class)> |  |
| **CopyFieldsFromExistingDocument** | bool |  |
| **DocumentLocation** | [DocumentLocation](#documentlocation-class) |  |
| **FileName** | string |  |
| **FolderUrl** | string |  |
| **Format** | [OutputFileFormat](#outputfileformat-enum) |  |
| **IsAssociatedWithDocForms** | bool |  |
| **IsTempFile** | bool |  |
| **SkipValidationForHiddenFields** | bool |  |
| **TempFileUrl** | string |  |
| **UpdateFolderPermissions** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## DocumentLibraryInformation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AbsoluteUrl** | string |  |
| **DriveId** | string |  |
| **FromCrossFarm** | bool |  |
| **Id** | Guid |  |
| **IsDefaultDocumentLibrary** | bool |  |
| **Modified** | DateTime |  |
| **ModifiedFriendlyDisplay** | string |  |
| **ServerRelativeUrl** | string |  |
| **Title** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## DocumentLocation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FolderId** | int |  |
| **LibraryId** | Guid |  |
| **SiteId** | Guid |  |
| **WebId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## DocumentTemplateType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Invalid** |  |
| **Word** |  |
| **Excel** |  |
| **PowerPoint** |  |
| **OneNote** |  |
| **ExcelForm** |  |
| **Visio** |  |
| **Max** |  |
## DraftVisibilityType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Reader** |  |
| **Author** |  |
| **Approver** |  |
## EffectiveBasePermissions Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **High** | string |  |
| **Low** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## EffectiveInformationRightsManagementSettings Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AllowPrint** | bool |  |
| **AllowScript** | bool |  |
| **AllowWriteCopy** | bool |  |
| **DisableDocumentBrowserView** | bool |  |
| **DocumentAccessExpireDays** | int |  |
| **DocumentLibraryProtectionExpireDate** | DateTime |  |
| **EnableDocumentAccessExpire** | bool |  |
| **EnableDocumentBrowserPublishingView** | bool |  |
| **EnableGroupProtection** | bool |  |
| **EnableLicenseCacheExpire** | bool |  |
| **GroupName** | string |  |
| **IrmEnabled** | bool |  |
| **LicenseCacheExpireDays** | int |  |
| **PolicyDescription** | string |  |
| **PolicyTitle** | string |  |
| **SettingSource** | [SPEffectiveInformationRightsManagementSettingsSource](#speffectiveinformationrightsmanagementsettingssource-enum) |  |
| **TemplateId** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **EffectiveInformationRightsManagementSettings(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## EffectiveInformationRightsManagementSettingsPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AllowPrint** | string |  |
| **AllowScript** | string |  |
| **AllowWriteCopy** | string |  |
| **DisableDocumentBrowserView** | string |  |
| **DocumentAccessExpireDays** | string |  |
| **DocumentLibraryProtectionExpireDate** | string |  |
| **EnableDocumentAccessExpire** | string |  |
| **EnableDocumentBrowserPublishingView** | string |  |
| **EnableGroupProtection** | string |  |
| **EnableLicenseCacheExpire** | string |  |
| **GroupName** | string |  |
| **IrmEnabled** | string |  |
| **LicenseCacheExpireDays** | string |  |
| **PolicyDescription** | string |  |
| **PolicyTitle** | string |  |
| **SettingSource** | string |  |
| **TemplateId** | string |  |
## EmployeeEngagement Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **EmployeeEngagement(ClientRuntimeContext context)** |  |
| **EmployeeEngagement(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **DashboardItem(ClientRuntimeContext context, string siteUrl)** | ClientResult<[DashboardItemInfo](#dashboarditeminfo-class)> |  |
| **GetAppSettingsInTeamsMobileXGeo(ClientRuntimeContext context, Guid siteId, string siteUrl)** | ClientResult<[MobileSettings](#mobilesettings-class)> |  |
| **GetConfiguredVivaConnectionsURL(ClientRuntimeContext context)** | ClientResult<string> |  |
| **GetEEConfigurationXGeo(ClientRuntimeContext context, Guid siteId)** | ClientResult<[ConfigurationData](#configurationdata-class)> |  |
| **GetHomeSiteTitleXgeo(ClientRuntimeContext context, Guid siteId, Guid webId, string forceLocale, string siteUrl)** | ClientResult<string> |  |
| **GetTargetedSitesAsEditor()** | IEnumerable<[TargetedSiteDetails](#targetedsitedetails-class)> |  |
| **GetTenantDashboardContentXGeo(ClientRuntimeContext context, string overrideLanguageCode)** | ClientResult<string> |  |
| **GetThemeDataXGeo(ClientRuntimeContext context, [HomeSiteReference](#homesitereference-class) affinityHomeSiteReference)** | ClientResult<string> |  |
| **GetVivaConnectionsUrlConfigurationXGeo(ClientRuntimeContext context, string adminConfiguredUrl)** | ClientResult<[VivaConnectionsUrlConfiguration](#vivaconnectionsurlconfiguration-class)> |  |
| **LikeNewsPostXGeo(ClientRuntimeContext context, string pageUrl, Guid listId, Guid listItemUniqueId, bool isLike)** | void |  |
| **VivaHomeConfigurationXGeo(ClientRuntimeContext context, bool shouldByPassCache)** | ClientResult<IDictionary<string, string>> |  |
## EncryptionOption Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AES256CBCKey** | byte[] |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## EnqueueJobInformation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **EnqueueJobStatus** | [EnqueueJobStatus](#enqueuejobstatus-enum) |  |
| **Message** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## EnqueueJobStatus Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Failed** |  |
| **Success** |  |
## eSign Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetAuditTrail(ClientRuntimeContext context, Guid documentId)** | ClientResult<string> |  |
| **GetSigningFields(ClientRuntimeContext context, Guid documentId)** | ClientResult<string> |  |
| **StartAgreementV2(ClientRuntimeContext context, [CreateAgreementModelV2](#createagreementmodelv2-class) startAgreement)** | ClientResult<string> |  |
## eSignInternal Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **AddAuditTrailEntry(ClientRuntimeContext context, [AddAuditTrailEntryModel](#addaudittrailentrymodel-class) addAuditTrailEntry)** | ClientResult<string> |  |
| **BillAgreement(ClientRuntimeContext context, Guid documentId)** | void |  |
| **CancelAgreement(ClientRuntimeContext context, [CancelAgreementModel](#cancelagreementmodel-class) cancelAgreement)** | void |  |
| **CleanupAgreement(ClientRuntimeContext context, Guid documentId)** | void |  |
| **CompleteAgreementV4(ClientRuntimeContext context, [CompleteAgreementModelV4](#completeagreementmodelv4-class) completeAgreement)** | ClientResult<string> |  |
| **DeclineAgreement(ClientRuntimeContext context, [DeclineAgreementModel](#declineagreementmodel-class) declineAgreement)** | void |  |
| **GetEsignSettings(ClientRuntimeContext context)** | ClientResult<string> |  |
| **InitializeAgreement(ClientRuntimeContext context, [InitializeAgreementModel](#initializeagreementmodel-class) initializeAgreement)** | ClientResult<string> |  |
| **SignAgreement(ClientRuntimeContext context, [SignAgreementModel](#signagreementmodel-class) signAgreement)** | void |  |
| **StartAgreementV2(ClientRuntimeContext context, [CreateAgreementModelV2](#createagreementmodelv2-class) startAgreement)** | ClientResult<string> |  |
| **UpdateAuditTrailEntry(ClientRuntimeContext context, [UpdateAuditTrailEntryModel](#updateaudittrailentrymodel-class) updateAuditTrailEntry)** | void |  |
## eSignSelectedWriteBackInternal Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **InitializeWriteBackFile(ClientRuntimeContext context, [InitializeWriteBackModel](#initializewritebackmodel-class) writeBackModel)** | ClientResult<string> |  |
| **UpdateWriteBackFile(ClientRuntimeContext context, [UpdateWriteBackFileModel](#updatewritebackfilemodel-class) updateWriteBackModel)** | ClientResult<string> |  |
## EventReceiverDefinition Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ReceiverAssembly** | string |  |
| **ReceiverClass** | string |  |
| **ReceiverId** | Guid |  |
| **ReceiverName** | string |  |
| **SequenceNumber** | int |  |
| **Synchronization** | [EventReceiverSynchronization](#eventreceiversynchronization-enum) |  |
| **EventType** | [EventReceiverType](#eventreceivertype-enum) |  |
| **ReceiverUrl** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **EventReceiverDefinition(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **DeleteObject()** | void |  |
| **Update()** | void |  |
## EventReceiverDefinitionCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[EventReceiverDefinition](#eventreceiverdefinition-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [EventReceiverDefinition](#eventreceiverdefinition-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **EventReceiverDefinitionCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Add([EventReceiverDefinitionCreationInformation](#eventreceiverdefinitioncreationinformation-class) eventReceiverCreationInformation)** | [EventReceiverDefinition](#eventreceiverdefinition-class) |  |
| **GetById(Guid eventReceiverId)** | [EventReceiverDefinition](#eventreceiverdefinition-class) |  |
## EventReceiverDefinitionCreationInformation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ReceiverAssembly** | string |  |
| **ReceiverClass** | string |  |
| **ReceiverName** | string |  |
| **SequenceNumber** | int |  |
| **Synchronization** | [EventReceiverSynchronization](#eventreceiversynchronization-enum) |  |
| **EventType** | [EventReceiverType](#eventreceivertype-enum) |  |
| **ReceiverUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## EventReceiverDefinitionPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **ReceiverAssembly** | string |  |
| **ReceiverClass** | string |  |
| **ReceiverId** | string |  |
| **ReceiverName** | string |  |
| **SequenceNumber** | string |  |
| **Synchronization** | string |  |
| **EventType** | string |  |
| **ReceiverUrl** | string |  |
## EventReceiverSynchronization Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **DefaultSynchronization** |  |
| **Synchronous** |  |
| **Asynchronous** |  |
| **UndefinedInternalOnly** |  |
## EventReceiverType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **ItemAdding** |  |
| **ItemUpdating** |  |
| **ItemDeleting** |  |
| **ItemCheckingIn** |  |
| **ItemCheckingOut** |  |
| **ItemUncheckingOut** |  |
| **ItemAttachmentAdding** |  |
| **ItemAttachmentDeleting** |  |
| **ItemFileMoving** |  |
| **ItemVersionDeleting** |  |
| **FieldAdding** |  |
| **FieldUpdating** |  |
| **FieldDeleting** |  |
| **ListAdding** |  |
| **ListDeleting** |  |
| **SiteDeleting** |  |
| **WebDeleting** |  |
| **WebMoving** |  |
| **WebAdding** |  |
| **SiteMovingFromGeoLocation** |  |
| **GroupAdding** |  |
| **GroupUpdating** |  |
| **GroupDeleting** |  |
| **GroupUserAdding** |  |
| **GroupUserDeleting** |  |
| **RoleDefinitionAdding** |  |
| **RoleDefinitionUpdating** |  |
| **RoleDefinitionDeleting** |  |
| **RoleAssignmentAdding** |  |
| **RoleAssignmentDeleting** |  |
| **InheritanceBreaking** |  |
| **InheritanceResetting** |  |
| **WorkflowStarting** |  |
| **StartOfAfterEvents** |  |
| **ItemAdded** |  |
| **ItemUpdated** |  |
| **ItemDeleted** |  |
| **ItemCheckedIn** |  |
| **ItemCheckedOut** |  |
| **ItemUncheckedOut** |  |
| **ItemAttachmentAdded** |  |
| **ItemAttachmentDeleted** |  |
| **ItemFileMoved** |  |
| **ItemFileConverted** |  |
| **ItemVersionDeleted** |  |
| **ItemQuotaExceeded** |  |
| **ItemLowLevelSchemaChanged** |  |
| **FieldAdded** |  |
| **FieldUpdated** |  |
| **FieldDeleted** |  |
| **ListAdded** |  |
| **ListDeleted** |  |
| **ListRestored** |  |
| **SiteDeleted** |  |
| **WebDeleted** |  |
| **WebMoved** |  |
| **WebProvisioned** |  |
| **WebRestored** |  |
| **GroupAdded** |  |
| **GroupUpdated** |  |
| **GroupDeleted** |  |
| **GroupUserAdded** |  |
| **GroupUserDeleted** |  |
| **RoleDefinitionAdded** |  |
| **RoleDefinitionUpdated** |  |
| **RoleDefinitionDeleted** |  |
| **RoleAssignmentAdded** |  |
| **RoleAssignmentDeleted** |  |
| **InheritanceBroken** |  |
| **InheritanceReset** |  |
| **WorkflowStarted** |  |
| **WorkflowPostponed** |  |
| **WorkflowCompleted** |  |
| **EntityInstanceAdded** |  |
| **EntityInstanceUpdated** |  |
| **EntityInstanceDeleted** |  |
| **AppInstalled** |  |
| **AppUpgraded** |  |
| **AppUninstalling** |  |
| **EmailReceived** |  |
| **ContextEvent** |  |
| **InvalidReceiver** |  |
## ExceptionDetails Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ErrorCode** | string |  |
| **IsExpectedException** | bool |  |
| **Message** | string |  |
| **StackTrace** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ExternalAppPrincipalCreationParameters Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AppIdentifier** | string |  |
| **ApplicationEndpointAuthorities** | IList<string> |  |
| **Credential** | [AppPrincipalCredential](#appprincipalcredential-class) |  |
| **DisplayName** | string |  |
| **RedirectAddresses** | IList<string> |  |
| **TrustedForDelegation** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FavoritedItemsParams Class

Namespace: Microsoft.SharePoint.Client

Base class: [BaseRequestParams](#baserequestparams-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **TypeId** | string |  |
| **Top** | int |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FavoriteItemCollection Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetFavoriteItems(ClientRuntimeContext context)** | ClientResult<string> |  |
## FavoriteListHomeItem Class

Namespace: Microsoft.SharePoint.Client

Base class: [ListHomeItem](#listhomeitem-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **favoritesOrder** | float |  |
| **lastPolled** | float |  |
| **order** | long |  |
| **TypeId** | string |  |
| **color** | string |  |
| **icon** | string |  |
| **isDefaultDocumentLibrary** | bool |  |
| **isDocLib** | bool |  |
| **listId** | string |  |
| **listUrl** | string |  |
| **siteAcronym** | string |  |
| **siteColor** | string |  |
| **siteIconUrl** | string |  |
| **siteId** | string |  |
| **siteTitle** | string |  |
| **siteUrl** | string |  |
| **title** | string |  |
| **webId** | string |  |
| **webTemplateConfiguration** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FavoriteLists Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **AddList(ClientRuntimeContext context, [FavoriteListHomeItem](#favoritelisthomeitem-class) favoriteList)** | ClientResult<[FavoriteListHomeItem](#favoritelisthomeitem-class)> |  |
| **GetListsBy(ClientRuntimeContext context, string siteId, string listId, int page)** | ClientResult<[FavoriteListHomeItem](#favoritelisthomeitem-class)[]> |  |
| **RemoveList(ClientRuntimeContext context, string siteId, string listId, string webId)** | ClientResult<[FavoriteListHomeItem](#favoritelisthomeitem-class)> |  |
| **ReorderList(ClientRuntimeContext context, [FavoriteListHomeItem](#favoritelisthomeitem-class) listToReorder, [FavoriteListHomeItem](#favoritelisthomeitem-class) listBefore, [FavoriteListHomeItem](#favoritelisthomeitem-class) listAfter)** | void |  |
| **UpdateList(ClientRuntimeContext context, [FavoriteListHomeItem](#favoritelisthomeitem-class) favoriteList)** | ClientResult<[FavoriteListHomeItem](#favoritelisthomeitem-class)> |  |
## FavoriteListsSubstrate Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **AddList(ClientRuntimeContext context, [FavoriteListHomeItem](#favoritelisthomeitem-class) list, string contentSource, string query)** | ClientResult<string> |  |
| **GetListsBy(ClientRuntimeContext context, string siteId, string listId, int page)** | ClientResult<string> |  |
| **RemoveList(ClientRuntimeContext context, string siteId, string listId, string webId)** | void |  |
| **UpdateList(ClientRuntimeContext context, [FavoriteListHomeItem](#favoritelisthomeitem-class) list)** | void |  |
## Feature Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DefinitionId** | Guid |  |
| **DisplayName** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **Feature(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## FeatureCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[Feature](#feature-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [Feature](#feature-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FeatureCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Add(Guid featureId, bool force, [FeatureDefinitionScope](#featuredefinitionscope-enum) featdefScope)** | [Feature](#feature-class) |  |
| **GetById(Guid featureId)** | [Feature](#feature-class) |  |
| **Remove(Guid featureId, bool force)** | void |  |
## FeatureDefinitionScope Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Farm** |  |
| **Site** |  |
| **Web** |  |
## FeaturePropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **DefinitionId** | string |  |
| **DisplayName** | string |  |
## Field Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AutofillInfo** | string |  |
| **AutoIndexed** | bool |  |
| **CanBeDeleted** | bool |  |
| **ClientSideComponentId** | Guid |  |
| **ClientSideComponentProperties** | string |  |
| **ClientValidationFormula** | string |  |
| **ClientValidationMessage** | string |  |
| **CustomFormatter** | string |  |
| **DefaultFormula** | string |  |
| **DefaultValue** | string |  |
| **Description** | string |  |
| **DescriptionResource** | [UserResource](#userresource-class) |  |
| **Direction** | string |  |
| **EnforceUniqueValues** | bool |  |
| **EntityPropertyName** | string |  |
| **Filterable** | bool |  |
| **FromBaseType** | bool |  |
| **Group** | string |  |
| **Hidden** | bool |  |
| **Id** | Guid |  |
| **Indexed** | bool |  |
| **IndexStatus** | [FieldIndexStatus](#fieldindexstatus-enum) |  |
| **InternalName** | string |  |
| **IsModern** | bool |  |
| **JSLink** | string |  |
| **NoCrawl** | bool |  |
| **PinnedToFiltersPane** | bool |  |
| **ReadOnlyField** | bool |  |
| **Required** | bool |  |
| **SchemaXml** | string |  |
| **SchemaXmlWithResourceTokens** | string |  |
| **Scope** | string |  |
| **Sealed** | bool |  |
| **ShowInFiltersPane** | [ShowInFiltersPaneStatus](#showinfilterspanestatus-enum) |  |
| **Sortable** | bool |  |
| **StaticName** | string |  |
| **Title** | string |  |
| **TitleResource** | [UserResource](#userresource-class) |  |
| **FieldTypeKind** | [FieldType](#fieldtype-enum) |  |
| **TypeAsString** | string |  |
| **TypeDisplayName** | string |  |
| **TypeShortDescription** | string |  |
| **ValidationFormula** | string |  |
| **ValidationMessage** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **Field(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **DeleteObject()** | void |  |
| **DisableIndex()** | ClientResult<[FieldIndexStatus](#fieldindexstatus-enum)> |  |
| **EnableIndex()** | ClientResult<[FieldIndexStatus](#fieldindexstatus-enum)> |  |
| **SetShowInDisplayForm(bool value)** | void |  |
| **SetShowInEditForm(bool value)** | void |  |
| **SetShowInNewForm(bool value)** | void |  |
| **Update()** | void |  |
| **UpdateAndPushChanges(bool pushChangesToLists)** | void |  |
| **ValidateSetValue([ListItem](#listitem-class) item, string value)** | void |  |
## FieldCalculated Class

Namespace: Microsoft.SharePoint.Client

Base class: [Field](#field-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **CurrencyLocaleId** | int |  |
| **DateFormat** | [DateTimeFieldFormatType](#datetimefieldformattype-enum) |  |
| **DisplayFormat** | int |  |
| **Formula** | string |  |
| **OutputType** | [FieldType](#fieldtype-enum) |  |
| **ShowAsPercentage** | bool |  |
| **AutofillInfo** | string |  |
| **AutoIndexed** | bool |  |
| **CanBeDeleted** | bool |  |
| **ClientSideComponentId** | Guid |  |
| **ClientSideComponentProperties** | string |  |
| **ClientValidationFormula** | string |  |
| **ClientValidationMessage** | string |  |
| **CustomFormatter** | string |  |
| **DefaultFormula** | string |  |
| **DefaultValue** | string |  |
| **Description** | string |  |
| **DescriptionResource** | [UserResource](#userresource-class) |  |
| **Direction** | string |  |
| **EnforceUniqueValues** | bool |  |
| **EntityPropertyName** | string |  |
| **Filterable** | bool |  |
| **FromBaseType** | bool |  |
| **Group** | string |  |
| **Hidden** | bool |  |
| **Id** | Guid |  |
| **Indexed** | bool |  |
| **IndexStatus** | [FieldIndexStatus](#fieldindexstatus-enum) |  |
| **InternalName** | string |  |
| **IsModern** | bool |  |
| **JSLink** | string |  |
| **NoCrawl** | bool |  |
| **PinnedToFiltersPane** | bool |  |
| **ReadOnlyField** | bool |  |
| **Required** | bool |  |
| **SchemaXml** | string |  |
| **SchemaXmlWithResourceTokens** | string |  |
| **Scope** | string |  |
| **Sealed** | bool |  |
| **ShowInFiltersPane** | [ShowInFiltersPaneStatus](#showinfilterspanestatus-enum) |  |
| **Sortable** | bool |  |
| **StaticName** | string |  |
| **Title** | string |  |
| **TitleResource** | [UserResource](#userresource-class) |  |
| **FieldTypeKind** | [FieldType](#fieldtype-enum) |  |
| **TypeAsString** | string |  |
| **TypeDisplayName** | string |  |
| **TypeShortDescription** | string |  |
| **ValidationFormula** | string |  |
| **ValidationMessage** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FieldCalculated(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## FieldCalculatedErrorValue Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ErrorMessage** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FieldCalculatedPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **CurrencyLocaleId** | string |  |
| **DateFormat** | string |  |
| **DisplayFormat** | string |  |
| **Formula** | string |  |
| **OutputType** | string |  |
| **ShowAsPercentage** | string |  |
## FieldChoice Class

Namespace: Microsoft.SharePoint.Client

Base class: [FieldMultiChoice](#fieldmultichoice-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **EditFormat** | [ChoiceFormatType](#choiceformattype-enum) |  |
| **FillInChoice** | bool |  |
| **Mappings** | string |  |
| **Choices** | string[] |  |
| **UnlimitedLengthInDocumentLibrary** | bool |  |
| **AutofillInfo** | string |  |
| **AutoIndexed** | bool |  |
| **CanBeDeleted** | bool |  |
| **ClientSideComponentId** | Guid |  |
| **ClientSideComponentProperties** | string |  |
| **ClientValidationFormula** | string |  |
| **ClientValidationMessage** | string |  |
| **CustomFormatter** | string |  |
| **DefaultFormula** | string |  |
| **DefaultValue** | string |  |
| **Description** | string |  |
| **DescriptionResource** | [UserResource](#userresource-class) |  |
| **Direction** | string |  |
| **EnforceUniqueValues** | bool |  |
| **EntityPropertyName** | string |  |
| **Filterable** | bool |  |
| **FromBaseType** | bool |  |
| **Group** | string |  |
| **Hidden** | bool |  |
| **Id** | Guid |  |
| **Indexed** | bool |  |
| **IndexStatus** | [FieldIndexStatus](#fieldindexstatus-enum) |  |
| **InternalName** | string |  |
| **IsModern** | bool |  |
| **JSLink** | string |  |
| **NoCrawl** | bool |  |
| **PinnedToFiltersPane** | bool |  |
| **ReadOnlyField** | bool |  |
| **Required** | bool |  |
| **SchemaXml** | string |  |
| **SchemaXmlWithResourceTokens** | string |  |
| **Scope** | string |  |
| **Sealed** | bool |  |
| **ShowInFiltersPane** | [ShowInFiltersPaneStatus](#showinfilterspanestatus-enum) |  |
| **Sortable** | bool |  |
| **StaticName** | string |  |
| **Title** | string |  |
| **TitleResource** | [UserResource](#userresource-class) |  |
| **FieldTypeKind** | [FieldType](#fieldtype-enum) |  |
| **TypeAsString** | string |  |
| **TypeDisplayName** | string |  |
| **TypeShortDescription** | string |  |
| **ValidationFormula** | string |  |
| **ValidationMessage** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FieldChoice(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## FieldChoicePropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **EditFormat** | string |  |
## FieldCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[Field](#field-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **SchemaXml** | string |  |
| **Item** | [Field](#field-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FieldCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Add([Field](#field-class) field)** | [Field](#field-class) |  |
| **AddDependentLookup(string displayName, [Field](#field-class) primaryLookupField, string lookupField)** | [Field](#field-class) |  |
| **AddFieldAsXml(string schemaXml, bool addToDefaultView, [AddFieldOptions](#addfieldoptions-enum) options)** | [Field](#field-class) |  |
| **GetById(Guid id)** | [Field](#field-class) |  |
| **GetByInternalNameOrTitle(string strName)** | [Field](#field-class) |  |
| **GetByTitle(string title)** | [Field](#field-class) |  |
## FieldCollectionPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **SchemaXml** | string |  |
## FieldComputed Class

Namespace: Microsoft.SharePoint.Client

Base class: [Field](#field-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **EnableLookup** | bool |  |
| **AutofillInfo** | string |  |
| **AutoIndexed** | bool |  |
| **CanBeDeleted** | bool |  |
| **ClientSideComponentId** | Guid |  |
| **ClientSideComponentProperties** | string |  |
| **ClientValidationFormula** | string |  |
| **ClientValidationMessage** | string |  |
| **CustomFormatter** | string |  |
| **DefaultFormula** | string |  |
| **DefaultValue** | string |  |
| **Description** | string |  |
| **DescriptionResource** | [UserResource](#userresource-class) |  |
| **Direction** | string |  |
| **EnforceUniqueValues** | bool |  |
| **EntityPropertyName** | string |  |
| **Filterable** | bool |  |
| **FromBaseType** | bool |  |
| **Group** | string |  |
| **Hidden** | bool |  |
| **Id** | Guid |  |
| **Indexed** | bool |  |
| **IndexStatus** | [FieldIndexStatus](#fieldindexstatus-enum) |  |
| **InternalName** | string |  |
| **IsModern** | bool |  |
| **JSLink** | string |  |
| **NoCrawl** | bool |  |
| **PinnedToFiltersPane** | bool |  |
| **ReadOnlyField** | bool |  |
| **Required** | bool |  |
| **SchemaXml** | string |  |
| **SchemaXmlWithResourceTokens** | string |  |
| **Scope** | string |  |
| **Sealed** | bool |  |
| **ShowInFiltersPane** | [ShowInFiltersPaneStatus](#showinfilterspanestatus-enum) |  |
| **Sortable** | bool |  |
| **StaticName** | string |  |
| **Title** | string |  |
| **TitleResource** | [UserResource](#userresource-class) |  |
| **FieldTypeKind** | [FieldType](#fieldtype-enum) |  |
| **TypeAsString** | string |  |
| **TypeDisplayName** | string |  |
| **TypeShortDescription** | string |  |
| **ValidationFormula** | string |  |
| **ValidationMessage** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FieldComputed(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## FieldComputedPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **EnableLookup** | string |  |
## FieldCurrency Class

Namespace: Microsoft.SharePoint.Client

Base class: [FieldNumber](#fieldnumber-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **CurrencyLocaleId** | int |  |
| **CommaSeparator** | bool |  |
| **CustomUnitName** | string |  |
| **CustomUnitOnRight** | bool |  |
| **DisplayFormat** | int |  |
| **MaximumValue** | double |  |
| **MinimumValue** | double |  |
| **ShowAsPercentage** | bool |  |
| **Unit** | string |  |
| **AutofillInfo** | string |  |
| **AutoIndexed** | bool |  |
| **CanBeDeleted** | bool |  |
| **ClientSideComponentId** | Guid |  |
| **ClientSideComponentProperties** | string |  |
| **ClientValidationFormula** | string |  |
| **ClientValidationMessage** | string |  |
| **CustomFormatter** | string |  |
| **DefaultFormula** | string |  |
| **DefaultValue** | string |  |
| **Description** | string |  |
| **DescriptionResource** | [UserResource](#userresource-class) |  |
| **Direction** | string |  |
| **EnforceUniqueValues** | bool |  |
| **EntityPropertyName** | string |  |
| **Filterable** | bool |  |
| **FromBaseType** | bool |  |
| **Group** | string |  |
| **Hidden** | bool |  |
| **Id** | Guid |  |
| **Indexed** | bool |  |
| **IndexStatus** | [FieldIndexStatus](#fieldindexstatus-enum) |  |
| **InternalName** | string |  |
| **IsModern** | bool |  |
| **JSLink** | string |  |
| **NoCrawl** | bool |  |
| **PinnedToFiltersPane** | bool |  |
| **ReadOnlyField** | bool |  |
| **Required** | bool |  |
| **SchemaXml** | string |  |
| **SchemaXmlWithResourceTokens** | string |  |
| **Scope** | string |  |
| **Sealed** | bool |  |
| **ShowInFiltersPane** | [ShowInFiltersPaneStatus](#showinfilterspanestatus-enum) |  |
| **Sortable** | bool |  |
| **StaticName** | string |  |
| **Title** | string |  |
| **TitleResource** | [UserResource](#userresource-class) |  |
| **FieldTypeKind** | [FieldType](#fieldtype-enum) |  |
| **TypeAsString** | string |  |
| **TypeDisplayName** | string |  |
| **TypeShortDescription** | string |  |
| **ValidationFormula** | string |  |
| **ValidationMessage** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FieldCurrency(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## FieldCurrencyPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **CurrencyLocaleId** | string |  |
## FieldDateTime Class

Namespace: Microsoft.SharePoint.Client

Base class: [Field](#field-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **DateTimeCalendarType** | [CalendarType](#calendartype-enum) |  |
| **DateFormat** | string |  |
| **DisplayFormat** | [DateTimeFieldFormatType](#datetimefieldformattype-enum) |  |
| **FriendlyDisplayFormat** | [DateTimeFieldFriendlyFormatType](#datetimefieldfriendlyformattype-enum) |  |
| **TimeFormat** | string |  |
| **AutofillInfo** | string |  |
| **AutoIndexed** | bool |  |
| **CanBeDeleted** | bool |  |
| **ClientSideComponentId** | Guid |  |
| **ClientSideComponentProperties** | string |  |
| **ClientValidationFormula** | string |  |
| **ClientValidationMessage** | string |  |
| **CustomFormatter** | string |  |
| **DefaultFormula** | string |  |
| **DefaultValue** | string |  |
| **Description** | string |  |
| **DescriptionResource** | [UserResource](#userresource-class) |  |
| **Direction** | string |  |
| **EnforceUniqueValues** | bool |  |
| **EntityPropertyName** | string |  |
| **Filterable** | bool |  |
| **FromBaseType** | bool |  |
| **Group** | string |  |
| **Hidden** | bool |  |
| **Id** | Guid |  |
| **Indexed** | bool |  |
| **IndexStatus** | [FieldIndexStatus](#fieldindexstatus-enum) |  |
| **InternalName** | string |  |
| **IsModern** | bool |  |
| **JSLink** | string |  |
| **NoCrawl** | bool |  |
| **PinnedToFiltersPane** | bool |  |
| **ReadOnlyField** | bool |  |
| **Required** | bool |  |
| **SchemaXml** | string |  |
| **SchemaXmlWithResourceTokens** | string |  |
| **Scope** | string |  |
| **Sealed** | bool |  |
| **ShowInFiltersPane** | [ShowInFiltersPaneStatus](#showinfilterspanestatus-enum) |  |
| **Sortable** | bool |  |
| **StaticName** | string |  |
| **Title** | string |  |
| **TitleResource** | [UserResource](#userresource-class) |  |
| **FieldTypeKind** | [FieldType](#fieldtype-enum) |  |
| **TypeAsString** | string |  |
| **TypeDisplayName** | string |  |
| **TypeShortDescription** | string |  |
| **ValidationFormula** | string |  |
| **ValidationMessage** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FieldDateTime(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## FieldDateTimePropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **DateTimeCalendarType** | string |  |
| **DateFormat** | string |  |
| **DisplayFormat** | string |  |
| **FriendlyDisplayFormat** | string |  |
| **TimeFormat** | string |  |
## FieldGeolocation Class

Namespace: Microsoft.SharePoint.Client

Base class: [Field](#field-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **AutofillInfo** | string |  |
| **AutoIndexed** | bool |  |
| **CanBeDeleted** | bool |  |
| **ClientSideComponentId** | Guid |  |
| **ClientSideComponentProperties** | string |  |
| **ClientValidationFormula** | string |  |
| **ClientValidationMessage** | string |  |
| **CustomFormatter** | string |  |
| **DefaultFormula** | string |  |
| **DefaultValue** | string |  |
| **Description** | string |  |
| **DescriptionResource** | [UserResource](#userresource-class) |  |
| **Direction** | string |  |
| **EnforceUniqueValues** | bool |  |
| **EntityPropertyName** | string |  |
| **Filterable** | bool |  |
| **FromBaseType** | bool |  |
| **Group** | string |  |
| **Hidden** | bool |  |
| **Id** | Guid |  |
| **Indexed** | bool |  |
| **IndexStatus** | [FieldIndexStatus](#fieldindexstatus-enum) |  |
| **InternalName** | string |  |
| **IsModern** | bool |  |
| **JSLink** | string |  |
| **NoCrawl** | bool |  |
| **PinnedToFiltersPane** | bool |  |
| **ReadOnlyField** | bool |  |
| **Required** | bool |  |
| **SchemaXml** | string |  |
| **SchemaXmlWithResourceTokens** | string |  |
| **Scope** | string |  |
| **Sealed** | bool |  |
| **ShowInFiltersPane** | [ShowInFiltersPaneStatus](#showinfilterspanestatus-enum) |  |
| **Sortable** | bool |  |
| **StaticName** | string |  |
| **Title** | string |  |
| **TitleResource** | [UserResource](#userresource-class) |  |
| **FieldTypeKind** | [FieldType](#fieldtype-enum) |  |
| **TypeAsString** | string |  |
| **TypeDisplayName** | string |  |
| **TypeShortDescription** | string |  |
| **ValidationFormula** | string |  |
| **ValidationMessage** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FieldGeolocation(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## FieldGeolocationValue Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Altitude** | double |  |
| **Latitude** | double |  |
| **Longitude** | double |  |
| **Measure** | double |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FieldGuid Class

Namespace: Microsoft.SharePoint.Client

Base class: [Field](#field-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **AutofillInfo** | string |  |
| **AutoIndexed** | bool |  |
| **CanBeDeleted** | bool |  |
| **ClientSideComponentId** | Guid |  |
| **ClientSideComponentProperties** | string |  |
| **ClientValidationFormula** | string |  |
| **ClientValidationMessage** | string |  |
| **CustomFormatter** | string |  |
| **DefaultFormula** | string |  |
| **DefaultValue** | string |  |
| **Description** | string |  |
| **DescriptionResource** | [UserResource](#userresource-class) |  |
| **Direction** | string |  |
| **EnforceUniqueValues** | bool |  |
| **EntityPropertyName** | string |  |
| **Filterable** | bool |  |
| **FromBaseType** | bool |  |
| **Group** | string |  |
| **Hidden** | bool |  |
| **Id** | Guid |  |
| **Indexed** | bool |  |
| **IndexStatus** | [FieldIndexStatus](#fieldindexstatus-enum) |  |
| **InternalName** | string |  |
| **IsModern** | bool |  |
| **JSLink** | string |  |
| **NoCrawl** | bool |  |
| **PinnedToFiltersPane** | bool |  |
| **ReadOnlyField** | bool |  |
| **Required** | bool |  |
| **SchemaXml** | string |  |
| **SchemaXmlWithResourceTokens** | string |  |
| **Scope** | string |  |
| **Sealed** | bool |  |
| **ShowInFiltersPane** | [ShowInFiltersPaneStatus](#showinfilterspanestatus-enum) |  |
| **Sortable** | bool |  |
| **StaticName** | string |  |
| **Title** | string |  |
| **TitleResource** | [UserResource](#userresource-class) |  |
| **FieldTypeKind** | [FieldType](#fieldtype-enum) |  |
| **TypeAsString** | string |  |
| **TypeDisplayName** | string |  |
| **TypeShortDescription** | string |  |
| **ValidationFormula** | string |  |
| **ValidationMessage** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FieldGuid(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## FieldIndexStatus Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Indexed** |  |
| **Enabling** |  |
| **Disabling** |  |
## FieldLink Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DisplayName** | string |  |
| **Hidden** | bool |  |
| **Id** | Guid |  |
| **Name** | string |  |
| **ReadOnly** | bool |  |
| **Required** | bool |  |
| **ShowInDisplayForm** | bool |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FieldLink(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **DeleteObject()** | void |  |
## FieldLinkCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[FieldLink](#fieldlink-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [FieldLink](#fieldlink-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FieldLinkCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Add([FieldLinkCreationInformation](#fieldlinkcreationinformation-class) parameters)** | [FieldLink](#fieldlink-class) |  |
| **GetById(Guid id)** | [FieldLink](#fieldlink-class) |  |
| **Reorder(string[] internalNames)** | void |  |
## FieldLinkCreationInformation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Field** | [Field](#field-class) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FieldLinkPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **DisplayName** | string |  |
| **Hidden** | string |  |
| **Id** | string |  |
| **Name** | string |  |
| **ReadOnly** | string |  |
| **Required** | string |  |
| **ShowInDisplayForm** | string |  |
## FieldLocation Class

Namespace: Microsoft.SharePoint.Client

Base class: [FieldMultiLineText](#fieldmultilinetext-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **AllowHyperlink** | bool |  |
| **AppendOnly** | bool |  |
| **IsLongHyperlink** | bool |  |
| **NumberOfLines** | int |  |
| **RestrictedMode** | bool |  |
| **RichText** | bool |  |
| **UnlimitedLengthInDocumentLibrary** | bool |  |
| **WikiLinking** | bool |  |
| **AutofillInfo** | string |  |
| **AutoIndexed** | bool |  |
| **CanBeDeleted** | bool |  |
| **ClientSideComponentId** | Guid |  |
| **ClientSideComponentProperties** | string |  |
| **ClientValidationFormula** | string |  |
| **ClientValidationMessage** | string |  |
| **CustomFormatter** | string |  |
| **DefaultFormula** | string |  |
| **DefaultValue** | string |  |
| **Description** | string |  |
| **DescriptionResource** | [UserResource](#userresource-class) |  |
| **Direction** | string |  |
| **EnforceUniqueValues** | bool |  |
| **EntityPropertyName** | string |  |
| **Filterable** | bool |  |
| **FromBaseType** | bool |  |
| **Group** | string |  |
| **Hidden** | bool |  |
| **Id** | Guid |  |
| **Indexed** | bool |  |
| **IndexStatus** | [FieldIndexStatus](#fieldindexstatus-enum) |  |
| **InternalName** | string |  |
| **IsModern** | bool |  |
| **JSLink** | string |  |
| **NoCrawl** | bool |  |
| **PinnedToFiltersPane** | bool |  |
| **ReadOnlyField** | bool |  |
| **Required** | bool |  |
| **SchemaXml** | string |  |
| **SchemaXmlWithResourceTokens** | string |  |
| **Scope** | string |  |
| **Sealed** | bool |  |
| **ShowInFiltersPane** | [ShowInFiltersPaneStatus](#showinfilterspanestatus-enum) |  |
| **Sortable** | bool |  |
| **StaticName** | string |  |
| **Title** | string |  |
| **TitleResource** | [UserResource](#userresource-class) |  |
| **FieldTypeKind** | [FieldType](#fieldtype-enum) |  |
| **TypeAsString** | string |  |
| **TypeDisplayName** | string |  |
| **TypeShortDescription** | string |  |
| **ValidationFormula** | string |  |
| **ValidationMessage** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FieldLocation(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## FieldLookup Class

Namespace: Microsoft.SharePoint.Client

Base class: [Field](#field-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **AllowMultipleValues** | bool |  |
| **DependentLookupInternalNames** | IList<string> |  |
| **IsDependentLookup** | bool |  |
| **IsRelationship** | bool |  |
| **LookupField** | string |  |
| **LookupList** | string |  |
| **LookupWebId** | Guid |  |
| **PrimaryFieldId** | string |  |
| **RelationshipDeleteBehavior** | [RelationshipDeleteBehaviorType](#relationshipdeletebehaviortype-enum) |  |
| **UnlimitedLengthInDocumentLibrary** | bool |  |
| **AutofillInfo** | string |  |
| **AutoIndexed** | bool |  |
| **CanBeDeleted** | bool |  |
| **ClientSideComponentId** | Guid |  |
| **ClientSideComponentProperties** | string |  |
| **ClientValidationFormula** | string |  |
| **ClientValidationMessage** | string |  |
| **CustomFormatter** | string |  |
| **DefaultFormula** | string |  |
| **DefaultValue** | string |  |
| **Description** | string |  |
| **DescriptionResource** | [UserResource](#userresource-class) |  |
| **Direction** | string |  |
| **EnforceUniqueValues** | bool |  |
| **EntityPropertyName** | string |  |
| **Filterable** | bool |  |
| **FromBaseType** | bool |  |
| **Group** | string |  |
| **Hidden** | bool |  |
| **Id** | Guid |  |
| **Indexed** | bool |  |
| **IndexStatus** | [FieldIndexStatus](#fieldindexstatus-enum) |  |
| **InternalName** | string |  |
| **IsModern** | bool |  |
| **JSLink** | string |  |
| **NoCrawl** | bool |  |
| **PinnedToFiltersPane** | bool |  |
| **ReadOnlyField** | bool |  |
| **Required** | bool |  |
| **SchemaXml** | string |  |
| **SchemaXmlWithResourceTokens** | string |  |
| **Scope** | string |  |
| **Sealed** | bool |  |
| **ShowInFiltersPane** | [ShowInFiltersPaneStatus](#showinfilterspanestatus-enum) |  |
| **Sortable** | bool |  |
| **StaticName** | string |  |
| **Title** | string |  |
| **TitleResource** | [UserResource](#userresource-class) |  |
| **FieldTypeKind** | [FieldType](#fieldtype-enum) |  |
| **TypeAsString** | string |  |
| **TypeDisplayName** | string |  |
| **TypeShortDescription** | string |  |
| **ValidationFormula** | string |  |
| **ValidationMessage** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FieldLookup(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## FieldLookupPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AllowMultipleValues** | string |  |
| **DependentLookupInternalNames** | string |  |
| **IsDependentLookup** | string |  |
| **IsRelationship** | string |  |
| **LookupField** | string |  |
| **LookupList** | string |  |
| **LookupWebId** | string |  |
| **PrimaryFieldId** | string |  |
| **RelationshipDeleteBehavior** | string |  |
| **UnlimitedLengthInDocumentLibrary** | string |  |
## FieldLookupValue Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **LookupId** | int |  |
| **LookupValue** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FieldMultiChoice Class

Namespace: Microsoft.SharePoint.Client

Base class: [Field](#field-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **FillInChoice** | bool |  |
| **Mappings** | string |  |
| **Choices** | string[] |  |
| **UnlimitedLengthInDocumentLibrary** | bool |  |
| **AutofillInfo** | string |  |
| **AutoIndexed** | bool |  |
| **CanBeDeleted** | bool |  |
| **ClientSideComponentId** | Guid |  |
| **ClientSideComponentProperties** | string |  |
| **ClientValidationFormula** | string |  |
| **ClientValidationMessage** | string |  |
| **CustomFormatter** | string |  |
| **DefaultFormula** | string |  |
| **DefaultValue** | string |  |
| **Description** | string |  |
| **DescriptionResource** | [UserResource](#userresource-class) |  |
| **Direction** | string |  |
| **EnforceUniqueValues** | bool |  |
| **EntityPropertyName** | string |  |
| **Filterable** | bool |  |
| **FromBaseType** | bool |  |
| **Group** | string |  |
| **Hidden** | bool |  |
| **Id** | Guid |  |
| **Indexed** | bool |  |
| **IndexStatus** | [FieldIndexStatus](#fieldindexstatus-enum) |  |
| **InternalName** | string |  |
| **IsModern** | bool |  |
| **JSLink** | string |  |
| **NoCrawl** | bool |  |
| **PinnedToFiltersPane** | bool |  |
| **ReadOnlyField** | bool |  |
| **Required** | bool |  |
| **SchemaXml** | string |  |
| **SchemaXmlWithResourceTokens** | string |  |
| **Scope** | string |  |
| **Sealed** | bool |  |
| **ShowInFiltersPane** | [ShowInFiltersPaneStatus](#showinfilterspanestatus-enum) |  |
| **Sortable** | bool |  |
| **StaticName** | string |  |
| **Title** | string |  |
| **TitleResource** | [UserResource](#userresource-class) |  |
| **FieldTypeKind** | [FieldType](#fieldtype-enum) |  |
| **TypeAsString** | string |  |
| **TypeDisplayName** | string |  |
| **TypeShortDescription** | string |  |
| **ValidationFormula** | string |  |
| **ValidationMessage** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FieldMultiChoice(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## FieldMultiChoicePropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **FillInChoice** | string |  |
| **Mappings** | string |  |
| **Choices** | string |  |
| **UnlimitedLengthInDocumentLibrary** | string |  |
## FieldMultiLineText Class

Namespace: Microsoft.SharePoint.Client

Base class: [Field](#field-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **AllowHyperlink** | bool |  |
| **AppendOnly** | bool |  |
| **IsLongHyperlink** | bool |  |
| **NumberOfLines** | int |  |
| **RestrictedMode** | bool |  |
| **RichText** | bool |  |
| **UnlimitedLengthInDocumentLibrary** | bool |  |
| **WikiLinking** | bool |  |
| **AutofillInfo** | string |  |
| **AutoIndexed** | bool |  |
| **CanBeDeleted** | bool |  |
| **ClientSideComponentId** | Guid |  |
| **ClientSideComponentProperties** | string |  |
| **ClientValidationFormula** | string |  |
| **ClientValidationMessage** | string |  |
| **CustomFormatter** | string |  |
| **DefaultFormula** | string |  |
| **DefaultValue** | string |  |
| **Description** | string |  |
| **DescriptionResource** | [UserResource](#userresource-class) |  |
| **Direction** | string |  |
| **EnforceUniqueValues** | bool |  |
| **EntityPropertyName** | string |  |
| **Filterable** | bool |  |
| **FromBaseType** | bool |  |
| **Group** | string |  |
| **Hidden** | bool |  |
| **Id** | Guid |  |
| **Indexed** | bool |  |
| **IndexStatus** | [FieldIndexStatus](#fieldindexstatus-enum) |  |
| **InternalName** | string |  |
| **IsModern** | bool |  |
| **JSLink** | string |  |
| **NoCrawl** | bool |  |
| **PinnedToFiltersPane** | bool |  |
| **ReadOnlyField** | bool |  |
| **Required** | bool |  |
| **SchemaXml** | string |  |
| **SchemaXmlWithResourceTokens** | string |  |
| **Scope** | string |  |
| **Sealed** | bool |  |
| **ShowInFiltersPane** | [ShowInFiltersPaneStatus](#showinfilterspanestatus-enum) |  |
| **Sortable** | bool |  |
| **StaticName** | string |  |
| **Title** | string |  |
| **TitleResource** | [UserResource](#userresource-class) |  |
| **FieldTypeKind** | [FieldType](#fieldtype-enum) |  |
| **TypeAsString** | string |  |
| **TypeDisplayName** | string |  |
| **TypeShortDescription** | string |  |
| **ValidationFormula** | string |  |
| **ValidationMessage** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FieldMultiLineText(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## FieldMultiLineTextPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AllowHyperlink** | string |  |
| **AppendOnly** | string |  |
| **IsLongHyperlink** | string |  |
| **NumberOfLines** | string |  |
| **RestrictedMode** | string |  |
| **RichText** | string |  |
| **UnlimitedLengthInDocumentLibrary** | string |  |
| **WikiLinking** | string |  |
## FieldNumber Class

Namespace: Microsoft.SharePoint.Client

Base class: [Field](#field-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **CommaSeparator** | bool |  |
| **CustomUnitName** | string |  |
| **CustomUnitOnRight** | bool |  |
| **DisplayFormat** | int |  |
| **MaximumValue** | double |  |
| **MinimumValue** | double |  |
| **ShowAsPercentage** | bool |  |
| **Unit** | string |  |
| **AutofillInfo** | string |  |
| **AutoIndexed** | bool |  |
| **CanBeDeleted** | bool |  |
| **ClientSideComponentId** | Guid |  |
| **ClientSideComponentProperties** | string |  |
| **ClientValidationFormula** | string |  |
| **ClientValidationMessage** | string |  |
| **CustomFormatter** | string |  |
| **DefaultFormula** | string |  |
| **DefaultValue** | string |  |
| **Description** | string |  |
| **DescriptionResource** | [UserResource](#userresource-class) |  |
| **Direction** | string |  |
| **EnforceUniqueValues** | bool |  |
| **EntityPropertyName** | string |  |
| **Filterable** | bool |  |
| **FromBaseType** | bool |  |
| **Group** | string |  |
| **Hidden** | bool |  |
| **Id** | Guid |  |
| **Indexed** | bool |  |
| **IndexStatus** | [FieldIndexStatus](#fieldindexstatus-enum) |  |
| **InternalName** | string |  |
| **IsModern** | bool |  |
| **JSLink** | string |  |
| **NoCrawl** | bool |  |
| **PinnedToFiltersPane** | bool |  |
| **ReadOnlyField** | bool |  |
| **Required** | bool |  |
| **SchemaXml** | string |  |
| **SchemaXmlWithResourceTokens** | string |  |
| **Scope** | string |  |
| **Sealed** | bool |  |
| **ShowInFiltersPane** | [ShowInFiltersPaneStatus](#showinfilterspanestatus-enum) |  |
| **Sortable** | bool |  |
| **StaticName** | string |  |
| **Title** | string |  |
| **TitleResource** | [UserResource](#userresource-class) |  |
| **FieldTypeKind** | [FieldType](#fieldtype-enum) |  |
| **TypeAsString** | string |  |
| **TypeDisplayName** | string |  |
| **TypeShortDescription** | string |  |
| **ValidationFormula** | string |  |
| **ValidationMessage** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FieldNumber(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## FieldNumberPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **CommaSeparator** | string |  |
| **CustomUnitName** | string |  |
| **CustomUnitOnRight** | string |  |
| **DisplayFormat** | string |  |
| **MaximumValue** | string |  |
| **MinimumValue** | string |  |
| **ShowAsPercentage** | string |  |
| **Unit** | string |  |
## FieldObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **DescriptionResource** | string |  |
| **TitleResource** | string |  |
## FieldPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AutofillInfo** | string |  |
| **AutoIndexed** | string |  |
| **CanBeDeleted** | string |  |
| **ClientSideComponentId** | string |  |
| **ClientSideComponentProperties** | string |  |
| **ClientValidationFormula** | string |  |
| **ClientValidationMessage** | string |  |
| **CustomFormatter** | string |  |
| **DefaultFormula** | string |  |
| **DefaultValue** | string |  |
| **Description** | string |  |
| **Direction** | string |  |
| **EnforceUniqueValues** | string |  |
| **EntityPropertyName** | string |  |
| **Filterable** | string |  |
| **FromBaseType** | string |  |
| **Group** | string |  |
| **Hidden** | string |  |
| **Id** | string |  |
| **Indexed** | string |  |
| **IndexStatus** | string |  |
| **InternalName** | string |  |
| **IsModern** | string |  |
| **JSLink** | string |  |
| **NoCrawl** | string |  |
| **PinnedToFiltersPane** | string |  |
| **ReadOnlyField** | string |  |
| **Required** | string |  |
| **SchemaXml** | string |  |
| **SchemaXmlWithResourceTokens** | string |  |
| **Scope** | string |  |
| **Sealed** | string |  |
| **ShowInFiltersPane** | string |  |
| **Sortable** | string |  |
| **StaticName** | string |  |
| **Title** | string |  |
| **FieldTypeKind** | string |  |
| **TypeAsString** | string |  |
| **TypeDisplayName** | string |  |
| **TypeShortDescription** | string |  |
| **ValidationFormula** | string |  |
| **ValidationMessage** | string |  |
## FieldRatingScale Class

Namespace: Microsoft.SharePoint.Client

Base class: [FieldMultiChoice](#fieldmultichoice-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **GridEndNumber** | int |  |
| **GridNAOptionText** | string |  |
| **GridStartNumber** | int |  |
| **GridTextRangeAverage** | string |  |
| **GridTextRangeHigh** | string |  |
| **GridTextRangeLow** | string |  |
| **RangeCount** | int |  |
| **FillInChoice** | bool |  |
| **Mappings** | string |  |
| **Choices** | string[] |  |
| **UnlimitedLengthInDocumentLibrary** | bool |  |
| **AutofillInfo** | string |  |
| **AutoIndexed** | bool |  |
| **CanBeDeleted** | bool |  |
| **ClientSideComponentId** | Guid |  |
| **ClientSideComponentProperties** | string |  |
| **ClientValidationFormula** | string |  |
| **ClientValidationMessage** | string |  |
| **CustomFormatter** | string |  |
| **DefaultFormula** | string |  |
| **DefaultValue** | string |  |
| **Description** | string |  |
| **DescriptionResource** | [UserResource](#userresource-class) |  |
| **Direction** | string |  |
| **EnforceUniqueValues** | bool |  |
| **EntityPropertyName** | string |  |
| **Filterable** | bool |  |
| **FromBaseType** | bool |  |
| **Group** | string |  |
| **Hidden** | bool |  |
| **Id** | Guid |  |
| **Indexed** | bool |  |
| **IndexStatus** | [FieldIndexStatus](#fieldindexstatus-enum) |  |
| **InternalName** | string |  |
| **IsModern** | bool |  |
| **JSLink** | string |  |
| **NoCrawl** | bool |  |
| **PinnedToFiltersPane** | bool |  |
| **ReadOnlyField** | bool |  |
| **Required** | bool |  |
| **SchemaXml** | string |  |
| **SchemaXmlWithResourceTokens** | string |  |
| **Scope** | string |  |
| **Sealed** | bool |  |
| **ShowInFiltersPane** | [ShowInFiltersPaneStatus](#showinfilterspanestatus-enum) |  |
| **Sortable** | bool |  |
| **StaticName** | string |  |
| **Title** | string |  |
| **TitleResource** | [UserResource](#userresource-class) |  |
| **FieldTypeKind** | [FieldType](#fieldtype-enum) |  |
| **TypeAsString** | string |  |
| **TypeDisplayName** | string |  |
| **TypeShortDescription** | string |  |
| **ValidationFormula** | string |  |
| **ValidationMessage** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FieldRatingScale(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## FieldRatingScalePropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **GridEndNumber** | string |  |
| **GridNAOptionText** | string |  |
| **GridStartNumber** | string |  |
| **GridTextRangeAverage** | string |  |
| **GridTextRangeHigh** | string |  |
| **GridTextRangeLow** | string |  |
| **RangeCount** | string |  |
## FieldRatingScaleQuestionAnswer Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Answer** | int |  |
| **Question** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FieldStringValues Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FieldValues** | Dictionary<string, string> |  |
| **Item** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FieldStringValues(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **RefreshLoad()** | void |  |
## FieldText Class

Namespace: Microsoft.SharePoint.Client

Base class: [Field](#field-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **MaxLength** | int |  |
| **AutofillInfo** | string |  |
| **AutoIndexed** | bool |  |
| **CanBeDeleted** | bool |  |
| **ClientSideComponentId** | Guid |  |
| **ClientSideComponentProperties** | string |  |
| **ClientValidationFormula** | string |  |
| **ClientValidationMessage** | string |  |
| **CustomFormatter** | string |  |
| **DefaultFormula** | string |  |
| **DefaultValue** | string |  |
| **Description** | string |  |
| **DescriptionResource** | [UserResource](#userresource-class) |  |
| **Direction** | string |  |
| **EnforceUniqueValues** | bool |  |
| **EntityPropertyName** | string |  |
| **Filterable** | bool |  |
| **FromBaseType** | bool |  |
| **Group** | string |  |
| **Hidden** | bool |  |
| **Id** | Guid |  |
| **Indexed** | bool |  |
| **IndexStatus** | [FieldIndexStatus](#fieldindexstatus-enum) |  |
| **InternalName** | string |  |
| **IsModern** | bool |  |
| **JSLink** | string |  |
| **NoCrawl** | bool |  |
| **PinnedToFiltersPane** | bool |  |
| **ReadOnlyField** | bool |  |
| **Required** | bool |  |
| **SchemaXml** | string |  |
| **SchemaXmlWithResourceTokens** | string |  |
| **Scope** | string |  |
| **Sealed** | bool |  |
| **ShowInFiltersPane** | [ShowInFiltersPaneStatus](#showinfilterspanestatus-enum) |  |
| **Sortable** | bool |  |
| **StaticName** | string |  |
| **Title** | string |  |
| **TitleResource** | [UserResource](#userresource-class) |  |
| **FieldTypeKind** | [FieldType](#fieldtype-enum) |  |
| **TypeAsString** | string |  |
| **TypeDisplayName** | string |  |
| **TypeShortDescription** | string |  |
| **ValidationFormula** | string |  |
| **ValidationMessage** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FieldText(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## FieldTextPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **MaxLength** | string |  |
## FieldThumbnail Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FieldThumbnail(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## FieldType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Invalid** |  |
| **Integer** |  |
| **Text** |  |
| **Note** |  |
| **DateTime** |  |
| **Counter** |  |
| **Choice** |  |
| **Lookup** |  |
| **Boolean** |  |
| **Number** |  |
| **Currency** |  |
| **URL** |  |
| **Computed** |  |
| **Threading** |  |
| **Guid** |  |
| **MultiChoice** |  |
| **GridChoice** |  |
| **Calculated** |  |
| **File** |  |
| **Attachments** |  |
| **User** |  |
| **Recurrence** |  |
| **CrossProjectLink** |  |
| **ModStat** |  |
| **Error** |  |
| **ContentTypeId** |  |
| **PageSeparator** |  |
| **ThreadIndex** |  |
| **WorkflowStatus** |  |
| **AllDayEvent** |  |
| **WorkflowEventType** |  |
| **Geolocation** |  |
| **OutcomeChoice** |  |
| **Location** |  |
| **Thumbnail** |  |
| **MaxItems** |  |
## FieldUrl Class

Namespace: Microsoft.SharePoint.Client

Base class: [Field](#field-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **DisplayFormat** | [UrlFieldFormatType](#urlfieldformattype-enum) |  |
| **AutofillInfo** | string |  |
| **AutoIndexed** | bool |  |
| **CanBeDeleted** | bool |  |
| **ClientSideComponentId** | Guid |  |
| **ClientSideComponentProperties** | string |  |
| **ClientValidationFormula** | string |  |
| **ClientValidationMessage** | string |  |
| **CustomFormatter** | string |  |
| **DefaultFormula** | string |  |
| **DefaultValue** | string |  |
| **Description** | string |  |
| **DescriptionResource** | [UserResource](#userresource-class) |  |
| **Direction** | string |  |
| **EnforceUniqueValues** | bool |  |
| **EntityPropertyName** | string |  |
| **Filterable** | bool |  |
| **FromBaseType** | bool |  |
| **Group** | string |  |
| **Hidden** | bool |  |
| **Id** | Guid |  |
| **Indexed** | bool |  |
| **IndexStatus** | [FieldIndexStatus](#fieldindexstatus-enum) |  |
| **InternalName** | string |  |
| **IsModern** | bool |  |
| **JSLink** | string |  |
| **NoCrawl** | bool |  |
| **PinnedToFiltersPane** | bool |  |
| **ReadOnlyField** | bool |  |
| **Required** | bool |  |
| **SchemaXml** | string |  |
| **SchemaXmlWithResourceTokens** | string |  |
| **Scope** | string |  |
| **Sealed** | bool |  |
| **ShowInFiltersPane** | [ShowInFiltersPaneStatus](#showinfilterspanestatus-enum) |  |
| **Sortable** | bool |  |
| **StaticName** | string |  |
| **Title** | string |  |
| **TitleResource** | [UserResource](#userresource-class) |  |
| **FieldTypeKind** | [FieldType](#fieldtype-enum) |  |
| **TypeAsString** | string |  |
| **TypeDisplayName** | string |  |
| **TypeShortDescription** | string |  |
| **ValidationFormula** | string |  |
| **ValidationMessage** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FieldUrl(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## FieldUrlPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **DisplayFormat** | string |  |
## FieldUrlValue Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Description** | string |  |
| **Url** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FieldUser Class

Namespace: Microsoft.SharePoint.Client

Base class: [FieldLookup](#fieldlookup-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **AllowDisplay** | bool |  |
| **Presence** | bool |  |
| **SelectionGroup** | int |  |
| **SelectionMode** | [FieldUserSelectionMode](#fielduserselectionmode-enum) |  |
| **UserDisplayOptions** | string |  |
| **AllowMultipleValues** | bool |  |
| **DependentLookupInternalNames** | IList<string> |  |
| **IsDependentLookup** | bool |  |
| **IsRelationship** | bool |  |
| **LookupField** | string |  |
| **LookupList** | string |  |
| **LookupWebId** | Guid |  |
| **PrimaryFieldId** | string |  |
| **RelationshipDeleteBehavior** | [RelationshipDeleteBehaviorType](#relationshipdeletebehaviortype-enum) |  |
| **UnlimitedLengthInDocumentLibrary** | bool |  |
| **AutofillInfo** | string |  |
| **AutoIndexed** | bool |  |
| **CanBeDeleted** | bool |  |
| **ClientSideComponentId** | Guid |  |
| **ClientSideComponentProperties** | string |  |
| **ClientValidationFormula** | string |  |
| **ClientValidationMessage** | string |  |
| **CustomFormatter** | string |  |
| **DefaultFormula** | string |  |
| **DefaultValue** | string |  |
| **Description** | string |  |
| **DescriptionResource** | [UserResource](#userresource-class) |  |
| **Direction** | string |  |
| **EnforceUniqueValues** | bool |  |
| **EntityPropertyName** | string |  |
| **Filterable** | bool |  |
| **FromBaseType** | bool |  |
| **Group** | string |  |
| **Hidden** | bool |  |
| **Id** | Guid |  |
| **Indexed** | bool |  |
| **IndexStatus** | [FieldIndexStatus](#fieldindexstatus-enum) |  |
| **InternalName** | string |  |
| **IsModern** | bool |  |
| **JSLink** | string |  |
| **NoCrawl** | bool |  |
| **PinnedToFiltersPane** | bool |  |
| **ReadOnlyField** | bool |  |
| **Required** | bool |  |
| **SchemaXml** | string |  |
| **SchemaXmlWithResourceTokens** | string |  |
| **Scope** | string |  |
| **Sealed** | bool |  |
| **ShowInFiltersPane** | [ShowInFiltersPaneStatus](#showinfilterspanestatus-enum) |  |
| **Sortable** | bool |  |
| **StaticName** | string |  |
| **Title** | string |  |
| **TitleResource** | [UserResource](#userresource-class) |  |
| **FieldTypeKind** | [FieldType](#fieldtype-enum) |  |
| **TypeAsString** | string |  |
| **TypeDisplayName** | string |  |
| **TypeShortDescription** | string |  |
| **ValidationFormula** | string |  |
| **ValidationMessage** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FieldUser(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## FieldUserPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AllowDisplay** | string |  |
| **Presence** | string |  |
| **SelectionGroup** | string |  |
| **SelectionMode** | string |  |
| **UserDisplayOptions** | string |  |
## FieldUserSelectionMode Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **PeopleOnly** |  |
| **PeopleAndGroups** |  |
| **GroupsOnly** |  |
## FieldUserValue Class

Namespace: Microsoft.SharePoint.Client

Base class: [FieldLookupValue](#fieldlookupvalue-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **Email** | string |  |
| **TypeId** | string |  |
| **LookupId** | int |  |
| **LookupValue** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **FromUser(string userName)** | [FieldUserValue](#fielduservalue-class) |  |
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FieldValuesWithUrl Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FieldValues** | IEnumerable<[CAFieldValue](#cafieldvalue-class)> |  |
| **ServerRedirectedEmbedUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## File Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Archived** | bool |  |
| **Author** | [User](#user-class) |  |
| **CheckedOutByUser** | [User](#user-class) |  |
| **CheckInComment** | string |  |
| **CheckOutType** | [CheckOutType](#checkouttype-enum) |  |
| **ComplianceInfo** | [ListItemComplianceInfo](#listitemcomplianceinfo-class) |  |
| **ContentTag** | string |  |
| **CustomizedPageStatus** | [CustomizedPageStatus](#customizedpagestatus-enum) |  |
| **ListId** | Guid |  |
| **EffectiveInformationRightsManagementSettings** | [EffectiveInformationRightsManagementSettings](#effectiveinformationrightsmanagementsettings-class) |  |
| **ETag** | string |  |
| **Exists** | bool |  |
| **ExistsAllowThrowForPolicyFailures** | bool |  |
| **ExistsWithException** | bool |  |
| **ExpirationDate** | DateTime |  |
| **HasAlternateContentStreams** | bool |  |
| **InformationRightsManagementSettings** | [InformationRightsManagementFileSettings](#informationrightsmanagementfilesettings-class) |  |
| **IrmEnabled** | bool |  |
| **Length** | long |  |
| **Level** | [FileLevel](#filelevel-enum) |  |
| **LinkingUri** | string |  |
| **LinkingUrl** | string |  |
| **ListItemAllFields** | [ListItem](#listitem-class) |  |
| **LockedByUser** | [User](#user-class) |  |
| **MajorVersion** | int |  |
| **MinorVersion** | int |  |
| **ModifiedBy** | [User](#user-class) |  |
| **Name** | string |  |
| **PageRenderType** | [ListPageRenderType](#listpagerendertype-enum) |  |
| **Properties** | [PropertyValues](#propertyvalues-class) |  |
| **ServerRedirectedUrl** | string |  |
| **ServerRelativePath** | [ResourcePath](#resourcepath-class) |  |
| **ServerRelativeUrl** | string |  |
| **SiteId** | Guid |  |
| **SuppressExpirationNotification** | bool |  |
| **TimeCreated** | DateTime |  |
| **TimeLastModified** | DateTime |  |
| **Title** | string |  |
| **UIVersion** | int |  |
| **UIVersionLabel** | string |  |
| **UniqueId** | Guid |  |
| **VersionEvents** | [FileVersionEventCollection](#fileversioneventcollection-class) |  |
| **VersionExpirationReport** | [FileVersionCollection](#fileversioncollection-class) |  |
| **Versions** | [FileVersionCollection](#fileversioncollection-class) |  |
| **VroomDriveID** | string |  |
| **VroomItemID** | string |  |
| **Web** | [Web](#web-class) |  |
| **WebId** | Guid |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **File(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **AddFileScannerWorkItem(string dispatchType, string jobType, string jobSubType, IDictionary<string, string> additionalJobAttributes)** | ClientResult<bool> |  |
| **Approve(string comment)** | void |  |
| **Archive()** | ClientResult<string> |  |
| **CancelUpload(Guid uploadId)** | void |  |
| **ChangeContentStorageSchema(string desiredSchema)** | ClientResult<bool> |  |
| **CheckAccessAndPostViewAuditEvent()** | ClientResult<bool> |  |
| **CheckIn(string comment, [CheckinType](#checkintype-enum) checkInType)** | void |  |
| **CheckOut()** | void |  |
| **ContinueUpload(Guid uploadId, long fileOffset, Stream stream)** | ClientResult<long> |  |
| **CopyTo(string strNewUrl, bool bOverWrite)** | void |  |
| **CopyToUsingPath([ResourcePath](#resourcepath-class) newPath, bool bOverWrite)** | void |  |
| **DeleteObject()** | void |  |
| **DeleteWithParameters([FileDeleteParameters](#filedeleteparameters-class) parameters)** | void |  |
| **Deny(string comment)** | void |  |
| **ExecuteCobaltRequest(Stream inputStream)** | ClientResult<Stream> |  |
| **FinishUpload(Guid uploadId, long fileOffset, Stream stream)** | [File](#file-class) |  |
| **FinishUploadWithChecksum(Guid uploadId, long fileOffset, string checksum, Stream stream)** | [File](#file-class) |  |
| **GetContentVerFromTag(ClientRuntimeContext context, string contentTag)** | ClientResult<int> |  |
| **GetImagePreviewUri(int width, int height, string clientType)** | ClientResult<string> |  |
| **GetImagePreviewUrl(int width, int height, string clientType)** | ClientResult<string> |  |
| **GetLimitedWebPartManager([PersonalizationScope](#personalizationscope-enum) scope)** | [LimitedWebPartManager](#limitedwebpartmanager-class) |  |
| **GetMediaServiceMetadata()** | ClientResult<[MediaServiceUpdateParameters](#mediaserviceupdateparameters-class)> |  |
| **GetPreAuthorizedAccessUrl(int expirationHours)** | ClientResult<string> |  |
| **GetPreAuthorizedAccessUrl2(int expirationHours, int expirationMinuites)** | ClientResult<string> |  |
| **GetUploadStatus(Guid uploadId)** | [UploadStatus](#uploadstatus-class) |  |
| **GetWOPIFrameUrl([SPWOPIFrameAction](#spwopiframeaction-enum) action)** | ClientResult<string> |  |
| **MoveTo(string newUrl, [MoveOperations](#moveoperations-enum) flags)** | void |  |
| **MoveToUsingPath([ResourcePath](#resourcepath-class) newPath, [MoveOperations](#moveoperations-enum) moveOperations)** | void |  |
| **OpenBinaryStream()** | ClientResult<Stream> |  |
| **OpenBinaryStreamWithOptions([SPOpenBinaryOptions](#spopenbinaryoptions-enum) openOptions)** | ClientResult<Stream> |  |
| **Publish(string comment)** | void |  |
| **Recycle()** | ClientResult<Guid> |  |
| **RecycleWithETag(string etagMatch)** | ClientResult<Guid> |  |
| **RecycleWithParameters([FileDeleteParameters](#filedeleteparameters-class) parameters)** | ClientResult<Guid> |  |
| **SaveBinary([FileSaveBinaryInformation](#filesavebinaryinformation-class) parameters)** | void |  |
| **SetExpirationDate(DateTime expirationDate)** | void |  |
| **SetMediaServiceMetadata([MediaServiceUpdateParameters](#mediaserviceupdateparameters-class) parameters)** | void |  |
| **StartUpload(Guid uploadId, Stream stream)** | ClientResult<long> |  |
| **StartUploadFile(Guid uploadId, Stream stream)** | [File](#file-class) |  |
| **Unarchive()** | ClientResult<string> |  |
| **UndoCheckOut()** | void |  |
| **UnPublish(string comment)** | void |  |
| **Update()** | void |  |
| **Upload(Guid uploadId, Stream stream)** | [File](#file-class) |  |
| **UploadWithChecksum(Guid uploadId, byte[] checksum, Stream stream)** | [File](#file-class) |  |
## FileArchiveStatus Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **TestArchive** |  |
| **Hydrating** |  |
| **SingleSidedArchive** |  |
| **DoubleSidedArchive** |  |
## FileCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[File](#file-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [File](#file-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FileCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Add([FileCreationInformation](#filecreationinformation-class) parameters)** | [File](#file-class) |  |
| **AddTemplateFile(string urlOfFile, [TemplateFileType](#templatefiletype-enum) templateFileType)** | [File](#file-class) |  |
| **AddUsingPath([ResourcePath](#resourcepath-class) path, [FileCollectionAddParameters](#filecollectionaddparameters-class) parameters, Stream contentStream)** | [File](#file-class) |  |
| **GetByUrl(string url)** | [File](#file-class) |  |
## FileCollectionAddParameters Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AutoCheckoutOnInvalidData** | bool |  |
| **EnsureUniqueFileName** | bool |  |
| **Overwrite** | bool |  |
| **XorHash** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FileCreationInformation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Content** | byte[] |  |
| **ContentStream** | Stream |  |
| **Overwrite** | bool |  |
| **Url** | string |  |
| **XorHash** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FileDeleteParameters Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **BypassCheckedOut** | bool |  |
| **BypassSharedLock** | bool |  |
| **ETagMatch** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FileLevel Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Published** |  |
| **Draft** |  |
| **Checkout** |  |
## FileObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Author** | string |  |
| **CheckedOutByUser** | string |  |
| **EffectiveInformationRightsManagementSettings** | string |  |
| **InformationRightsManagementSettings** | string |  |
| **ListItemAllFields** | string |  |
| **LockedByUser** | string |  |
| **ModifiedBy** | string |  |
| **Properties** | string |  |
| **VersionEvents** | string |  |
| **VersionExpirationReport** | string |  |
| **Versions** | string |  |
| **Web** | string |  |
## FilePropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Archived** | string |  |
| **CheckInComment** | string |  |
| **CheckOutType** | string |  |
| **ComplianceInfo** | string |  |
| **ContentTag** | string |  |
| **CustomizedPageStatus** | string |  |
| **ListId** | string |  |
| **ETag** | string |  |
| **Exists** | string |  |
| **ExistsAllowThrowForPolicyFailures** | string |  |
| **ExistsWithException** | string |  |
| **ExpirationDate** | string |  |
| **HasAlternateContentStreams** | string |  |
| **IrmEnabled** | string |  |
| **Length** | string |  |
| **Level** | string |  |
| **LinkingUri** | string |  |
| **LinkingUrl** | string |  |
| **MajorVersion** | string |  |
| **MinorVersion** | string |  |
| **Name** | string |  |
| **PageRenderType** | string |  |
| **ServerRedirectedUrl** | string |  |
| **ServerRelativePath** | string |  |
| **ServerRelativeUrl** | string |  |
| **SiteId** | string |  |
| **SuppressExpirationNotification** | string |  |
| **TimeCreated** | string |  |
| **TimeLastModified** | string |  |
| **Title** | string |  |
| **UIVersion** | string |  |
| **UIVersionLabel** | string |  |
| **UniqueId** | string |  |
| **VroomDriveID** | string |  |
| **VroomItemID** | string |  |
| **WebId** | string |  |
## FileSaveBinaryInformation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CheckRequiredFields** | bool |  |
| **Content** | byte[] |  |
| **ContentStream** | Stream |  |
| **ETag** | string |  |
| **FieldValues** | IDictionary<string, Object> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FileSystemObjectType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **File** |  |
| **Folder** |  |
| **Web** |  |
| **Invalid** |  |
## FileVersion Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CheckInComment** | string |  |
| **Created** | DateTime |  |
| **CreatedBy** | [User](#user-class) |  |
| **ExpirationDate** | string |  |
| **ID** | int |  |
| **IsCurrentVersion** | bool |  |
| **Length** | long |  |
| **Size** | int |  |
| **SnapshotDate** | string |  |
| **Url** | string |  |
| **VersionLabel** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FileVersion(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **DeleteObject()** | void |  |
| **OpenBinaryStream()** | ClientResult<Stream> |  |
| **OpenBinaryStreamWithOptions([SPOpenBinaryOptions](#spopenbinaryoptions-enum) openOptions)** | ClientResult<Stream> |  |
| **SetExpirationDate(DateTime expirationDate)** | void |  |
## FileVersionBatchDeleteMode Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **DeleteOlderThanDays** |  |
| **CountLimits** |  |
| **AutomaticTrim** |  |
| **ByListPolicy** |  |
| **None** |  |
## FileVersionBatchDeleteParameters Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **BatchDeleteMode** | [FileVersionBatchDeleteMode](#fileversionbatchdeletemode-enum) |  |
| **BypassSiteLock** | bool |  |
| **DeleteOlderThanDays** | int |  |
| **FileTypeSelections** | [VersionPolicySelectionParameters](#versionpolicyselectionparameters-class) |  |
| **MajorVersionLimit** | int |  |
| **MajorWithMinorVersionsLimit** | int |  |
| **SyncListPolicy** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FileVersionCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[FileVersion](#fileversion-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [FileVersion](#fileversion-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FileVersionCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **DeleteAll()** | void |  |
| **DeleteByID(int vid)** | void |  |
| **DeleteByLabel(string versionlabel)** | void |  |
| **GetById(int versionid)** | [FileVersion](#fileversion-class) |  |
| **RecycleByID(int vid)** | void |  |
| **RecycleByLabel(string versionlabel)** | void |  |
| **RestoreByLabel(string versionlabel)** | void |  |
## FileVersionEvent Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Editor** | string |  |
| **EditorEmail** | string |  |
| **SharedByUser** | [SharedWithUser](#sharedwithuser-class) |  |
| **SharedWithUsers** | [SharedWithUserCollection](#sharedwithusercollection-class) |  |
| **Time** | DateTime |  |
| **EventType** | [FileVersionEventType](#fileversioneventtype-enum) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FileVersionEvent(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## FileVersionEventCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[FileVersionEvent](#fileversionevent-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [FileVersionEvent](#fileversionevent-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FileVersionEventCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## FileVersionEventPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Editor** | string |  |
| **EditorEmail** | string |  |
| **SharedByUser** | string |  |
| **SharedWithUsers** | string |  |
| **Time** | string |  |
| **EventType** | string |  |
## FileVersionEventType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Share** |  |
| **Rename** |  |
| **Restore** |  |
| **MaxServerType** |  |
| **FromClient** |  |
## FileVersionObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **CreatedBy** | string |  |
## FileVersionPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **CheckInComment** | string |  |
| **Created** | string |  |
| **ExpirationDate** | string |  |
| **ID** | string |  |
| **IsCurrentVersion** | string |  |
| **Length** | string |  |
| **Size** | string |  |
| **SnapshotDate** | string |  |
| **Url** | string |  |
| **VersionLabel** | string |  |
## FlowSynchronizationResult Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **SynchronizationData** | string |  |
| **SynchronizationStatus** | [FlowSynchronizationStatus](#flowsynchronizationstatus-enum) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FlowSynchronizationResult(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## FlowSynchronizationResultPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **SynchronizationData** | string |  |
| **SynchronizationStatus** | string |  |
## FlowSynchronizationStatus Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Success** |  |
| **NotFound** |  |
| **Forbidden** |  |
| **TimeOut** |  |
| **UnexpectedError** |  |
| **BadRequest** |  |
| **Suspended** |  |
| **Running** |  |
## Folder Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ContentTypeOrder** | IList<[ContentTypeId](#contenttypeid-class)> |  |
| **Exists** | bool |  |
| **ExistsAllowThrowForPolicyFailures** | bool |  |
| **ExistsWithException** | bool |  |
| **Files** | [FileCollection](#filecollection-class) |  |
| **IsWOPIEnabled** | bool |  |
| **ListItemAllFields** | [ListItem](#listitem-class) |  |
| **ItemCount** | int |  |
| **Name** | string |  |
| **ParentFolder** | [Folder](#folder-class) |  |
| **ProgID** | string |  |
| **Properties** | [PropertyValues](#propertyvalues-class) |  |
| **ServerRelativePath** | [ResourcePath](#resourcepath-class) |  |
| **ServerRelativeUrl** | string |  |
| **StorageMetrics** | [StorageMetrics](#storagemetrics-class) |  |
| **Folders** | [FolderCollection](#foldercollection-class) |  |
| **TimeCreated** | DateTime |  |
| **TimeLastModified** | DateTime |  |
| **UniqueContentTypeOrder** | IList<[ContentTypeId](#contenttypeid-class)> |  |
| **UniqueId** | Guid |  |
| **WelcomePage** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **Folder(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **AddSubFolder(string leafName)** | void |  |
| **AddSubFolderUsingPath([ResourcePath](#resourcepath-class) leafPath)** | void |  |
| **DeleteObject()** | void |  |
| **DeleteWithParameters([FolderDeleteParameters](#folderdeleteparameters-class) parameters)** | void |  |
| **GetChanges([ChangeQuery](#changequery-class) query)** | [ChangeCollection](#changecollection-class) |  |
| **GetListItemChanges([ChangeQuery](#changequery-class) query)** | [ChangeCollection](#changecollection-class) |  |
| **MoveTo(string newUrl)** | void |  |
| **MoveToUsingPath([ResourcePath](#resourcepath-class) newPath)** | void |  |
| **Recycle()** | ClientResult<Guid> |  |
| **RecycleWithParameters([FolderDeleteParameters](#folderdeleteparameters-class) parameters)** | ClientResult<Guid> |  |
| **StartDelete()** | ClientResult<Guid> |  |
| **Update()** | void |  |
## FolderCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[Folder](#folder-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [Folder](#folder-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FolderCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Add(string url)** | [Folder](#folder-class) |  |
| **AddUsingPath([ResourcePath](#resourcepath-class) path, [FolderCollectionAddParameters](#foldercollectionaddparameters-class) parameters)** | [Folder](#folder-class) |  |
| **AddWithOverwrite(string url, bool overwrite)** | [Folder](#folder-class) |  |
| **GetByPath([ResourcePath](#resourcepath-class) path)** | [Folder](#folder-class) |  |
| **GetByUrl(string url)** | [Folder](#folder-class) |  |
## FolderCollectionAddParameters Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **EnsureUniqueFileName** | bool |  |
| **Overwrite** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FolderColoringInformation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ColorHex** | string |  |
| **ColorTag** | string |  |
| **Emoji** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FolderDeleteParameters Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **BypassCheckedOut** | bool |  |
| **BypassSharedLock** | bool |  |
| **DeleteIfEmpty** | bool |  |
| **ETagMatch** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FolderObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Files** | string |  |
| **ListItemAllFields** | string |  |
| **ParentFolder** | string |  |
| **Properties** | string |  |
| **StorageMetrics** | string |  |
| **Folders** | string |  |
## FolderPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **ContentTypeOrder** | string |  |
| **Exists** | string |  |
| **ExistsAllowThrowForPolicyFailures** | string |  |
| **ExistsWithException** | string |  |
| **IsWOPIEnabled** | string |  |
| **ItemCount** | string |  |
| **Name** | string |  |
| **ProgID** | string |  |
| **ServerRelativePath** | string |  |
| **ServerRelativeUrl** | string |  |
| **TimeCreated** | string |  |
| **TimeLastModified** | string |  |
| **UniqueContentTypeOrder** | string |  |
| **UniqueId** | string |  |
| **WelcomePage** | string |  |
## FollowedSitesParams Class

Namespace: Microsoft.SharePoint.Client

Base class: [BaseRequestParams](#baserequestparams-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **TypeId** | string |  |
| **Top** | int |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FontOption Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **fontFace** | string |  |
| **fontFamilyKey** | string |  |
| **fontVariantWeight** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FontPackageCreationParameters Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **IsHidden** | bool |  |
| **PackageJson** | string |  |
| **Title** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FontPackageStore Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Tenant** |  |
| **OutOfBox** |  |
| **Site** |  |
## FooterAlignment Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Right** |  |
| **Middle** |  |
| **Left** |  |
## FooterLayoutType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Simple** |  |
| **Extended** |  |
| **Stacked** |  |
## FooterVariantThemeType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Strong** |  |
| **Neutral** |  |
| **Soft** |  |
| **None** |  |
## Form Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Id** | Guid |  |
| **ResourcePath** | [ResourcePath](#resourcepath-class) |  |
| **ServerRelativeUrl** | string |  |
| **FormType** | [PageType](#pagetype-enum) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **Form(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## FormCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[Form](#form-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [Form](#form-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FormCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetById(Guid id)** | [Form](#form-class) |  |
| **GetByPageType([PageType](#pagetype-enum) formType)** | [Form](#form-class) |  |
## FormDigestInfo Class

Namespace: Microsoft.SharePoint.Client



### Properties

| Name | Type | Summary |
|---|---|---|
| **DigestValue** | string |  |
| **Expiration** | DateTime |  |
| **RequestSchemaVersion** | Version |  |
## FormPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Id** | string |  |
| **ResourcePath** | string |  |
| **ServerRelativeUrl** | string |  |
| **FormType** | string |  |
## GetListItemVersionsParameters Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ListItemVersionCollectionPosition** | [ListItemVersionCollectionPosition](#listitemversioncollectionposition-class) |  |
| **RowLimit** | uint |  |
| **SortDescending** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## GetListsParameters Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ListCollectionPosition** | [ListCollectionPosition](#listcollectionposition-class) |  |
| **RowLimit** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## GetNextAgreementWorkFlowRequest Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CurrentState** | [SPAgreementState](#spagreementstate-enum) |  |
| **DocumentUri** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## GridInitInfoType Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ControllerId** | string |  |
| **GridSerializer** | string |  |
| **JsInitObj** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## Group Class

Namespace: Microsoft.SharePoint.Client

Base class: [Principal](#principal-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **AllowMembersEditMembership** | bool |  |
| **AllowRequestToJoinLeave** | bool |  |
| **AutoAcceptRequestToJoinLeave** | bool |  |
| **CanCurrentUserEditMembership** | bool |  |
| **CanCurrentUserManageGroup** | bool |  |
| **CanCurrentUserViewMembership** | bool |  |
| **ContainsCurrentUser** | bool |  |
| **Description** | string |  |
| **OnlyAllowMembersViewMembership** | bool |  |
| **Owner** | [Principal](#principal-class) |  |
| **OwnerTitle** | string |  |
| **RequestToJoinLeaveEmailSetting** | string |  |
| **Users** | [UserCollection](#usercollection-class) |  |
| **Id** | int |  |
| **IsHiddenInUI** | bool |  |
| **LoginName** | string |  |
| **Title** | string |  |
| **PrincipalType** | [PrincipalType](#principaltype-enum) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **Group(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Update()** | void |  |
## GroupCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[Group](#group-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [Group](#group-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **GroupCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Add([GroupCreationInformation](#groupcreationinformation-class) parameters)** | [Group](#group-class) |  |
| **GetById(int id)** | [Group](#group-class) |  |
| **GetByName(string name)** | [Group](#group-class) |  |
| **Remove([Group](#group-class) group)** | void |  |
| **RemoveById(int id)** | void |  |
| **RemoveByLoginName(string loginName)** | void |  |
## GroupCreationInformation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Description** | string |  |
| **Title** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## GroupObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Owner** | string |  |
| **Users** | string |  |
## GroupPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AllowMembersEditMembership** | string |  |
| **AllowRequestToJoinLeave** | string |  |
| **AutoAcceptRequestToJoinLeave** | string |  |
| **CanCurrentUserEditMembership** | string |  |
| **CanCurrentUserManageGroup** | string |  |
| **CanCurrentUserViewMembership** | string |  |
| **ContainsCurrentUser** | string |  |
| **Description** | string |  |
| **OnlyAllowMembersViewMembership** | string |  |
| **OwnerTitle** | string |  |
| **RequestToJoinLeaveEmailSetting** | string |  |
## Hashtag Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Actor** | string |  |
| **Application** | string |  |
| **Label** | string |  |
| **Timestamp** | DateTime |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## HeaderLayoutType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Standard** |  |
| **Compact** |  |
| **Minimal** |  |
| **Extended** |  |
## HomeSiteNavConfiguration Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **IsEnabled** | bool |  |
| **LogoHash** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## HomeSiteReference Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Audiences** | IList<Guid> |  |
| **SiteFlags** | [TargetedSiteFlags](#targetedsiteflags-enum) |  |
| **SiteId** | Guid |  |
| **WebId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## HomeSitesDetails Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Audiences** | IList<Guid> |  |
| **IsInDraftMode** | bool |  |
| **IsVivaBackendSite** | bool |  |
| **MatchingAudiences** | IList<Guid> |  |
| **SiteId** | Guid |  |
| **TargetedLicenseType** | [TargetedLicenseType](#targetedlicensetype-enum) |  |
| **Title** | string |  |
| **Url** | string |  |
| **VivaConnectionsDefaultStart** | bool |  |
| **WebId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## HTMLFieldSecuritySetting Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **allowedDomains** | IList<string> |  |
| **allowEmbedding** | short |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## HubSiteCreationInformation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Description** | string |  |
| **EnablePermissionsSync** | bool |  |
| **EnforcedECTs** | string |  |
| **EnforcedECTsVersion** | int |  |
| **HideNameInNavigation** | bool |  |
| **LogoUrl** | string |  |
| **ParentHubSiteId** | Guid |  |
| **PermissionsSyncTag** | int |  |
| **RequiresJoinApproval** | bool |  |
| **SiteDesignId** | Guid |  |
| **SiteId** | Guid |  |
| **SiteUrl** | string |  |
| **Targets** | string |  |
| **TenantInstanceId** | Guid |  |
| **Title** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## InformationRightsManagementFileSettings Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AllowPrint** | bool |  |
| **AllowScript** | bool |  |
| **AllowWriteCopy** | bool |  |
| **DisableDocumentBrowserView** | bool |  |
| **DocumentAccessExpireDays** | int |  |
| **EnableDocumentAccessExpire** | bool |  |
| **EnableDocumentBrowserPublishingView** | bool |  |
| **EnableGroupProtection** | bool |  |
| **EnableLicenseCacheExpire** | bool |  |
| **GroupName** | string |  |
| **IrmEnabled** | bool |  |
| **LicenseCacheExpireDays** | int |  |
| **PolicyDescription** | string |  |
| **PolicyTitle** | string |  |
| **TemplateId** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **InformationRightsManagementFileSettings(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Reset()** | void |  |
| **Update()** | void |  |
## InformationRightsManagementFileSettingsPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AllowPrint** | string |  |
| **AllowScript** | string |  |
| **AllowWriteCopy** | string |  |
| **DisableDocumentBrowserView** | string |  |
| **DocumentAccessExpireDays** | string |  |
| **EnableDocumentAccessExpire** | string |  |
| **EnableDocumentBrowserPublishingView** | string |  |
| **EnableGroupProtection** | string |  |
| **EnableLicenseCacheExpire** | string |  |
| **GroupName** | string |  |
| **IrmEnabled** | string |  |
| **LicenseCacheExpireDays** | string |  |
| **PolicyDescription** | string |  |
| **PolicyTitle** | string |  |
| **TemplateId** | string |  |
## InformationRightsManagementSettings Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AllowPrint** | bool |  |
| **AllowScript** | bool |  |
| **AllowWriteCopy** | bool |  |
| **DisableDocumentBrowserView** | bool |  |
| **DocumentAccessExpireDays** | int |  |
| **DocumentLibraryProtectionExpireDate** | DateTime |  |
| **EnableDocumentAccessExpire** | bool |  |
| **EnableDocumentBrowserPublishingView** | bool |  |
| **EnableGroupProtection** | bool |  |
| **EnableLicenseCacheExpire** | bool |  |
| **GroupName** | string |  |
| **LicenseCacheExpireDays** | int |  |
| **PolicyDescription** | string |  |
| **PolicyTitle** | string |  |
| **TemplateId** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **InformationRightsManagementSettings(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Reset()** | void |  |
| **Update()** | void |  |
## InformationRightsManagementSettingsPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AllowPrint** | string |  |
| **AllowScript** | string |  |
| **AllowWriteCopy** | string |  |
| **DisableDocumentBrowserView** | string |  |
| **DocumentAccessExpireDays** | string |  |
| **DocumentLibraryProtectionExpireDate** | string |  |
| **EnableDocumentAccessExpire** | string |  |
| **EnableDocumentBrowserPublishingView** | string |  |
| **EnableGroupProtection** | string |  |
| **EnableLicenseCacheExpire** | string |  |
| **GroupName** | string |  |
| **LicenseCacheExpireDays** | string |  |
| **PolicyDescription** | string |  |
| **PolicyTitle** | string |  |
| **TemplateId** | string |  |
## IngestionTaskKey Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **IngestionTableAccountKey** | string |  |
| **IngestionTableAccountName** | string |  |
| **JobId** | string |  |
| **TaskId** | string |  |
| **TenantName** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## InsertFieldResponse Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FailedInsertions** | IList<[FieldItemInsertionDetails](#fielditeminsertiondetails-class)> |  |
| **SuccessfulInsertions** | IList<[FieldItemInsertionDetails](#fielditeminsertiondetails-class)> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ItemOrderUpdateValue Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **HasException** | bool |  |
| **ItemId** | int |  |
| **UpdatedOrder** | float |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## KnowledgeHub Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **KnowledgeHub(ClientRuntimeContext context)** |  |
| **KnowledgeHub(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## KnowledgeHubSiteReference Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **SiteId** | Guid |  |
| **Url** | string |  |
| **WebId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## KnowledgeSite Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **publish(ClientRuntimeContext context, [DocumentPublishRequest](#documentpublishrequest-class) documentPublishRequest)** | ClientResult<[DocumentPublishResponse](#documentpublishresponse-class)> |  |
| **unpublish(ClientRuntimeContext context, [DocumentUnpublishRequest](#documentunpublishrequest-class) documentUnpublishRequest)** | ClientResult<[DocumentUnpublishResponse](#documentunpublishresponse-class)> |  |
## LabelAccessControlData Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ErrorDetails** | [ExceptionDetails](#exceptiondetails-class) |  |
| **HasAccessToLabel** | bool |  |
| **PrincipalName** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## Language Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DisplayName** | string |  |
| **LanguageTag** | string |  |
| **Lcid** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## LanguageCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[Language](#language-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [Language](#language-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **LanguageCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetById(int id)** | ClientResult<[Language](#language-class)> |  |
## LibraryDetails Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **BaseTemplateType** | int |  |
| **IsApprovalsEnabled** | bool |  |
| **ListId** | string |  |
| **ListItemEntityTypeFullName** | string |  |
| **ListName** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## List Class

Namespace: Microsoft.SharePoint.Client

Base class: [SecurableObject](#securableobject-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **AdditionalUXProperties** | string |  |
| **AllowContentTypes** | bool |  |
| **AllowDeletion** | bool |  |
| **Author** | [User](#user-class) |  |
| **BaseTemplate** | int |  |
| **BaseType** | [BaseType](#basetype-enum) |  |
| **BrowserFileHandling** | [BrowserFileHandling](#browserfilehandling-enum) |  |
| **Color** | string |  |
| **ContentTypes** | [ContentTypeCollection](#contenttypecollection-class) |  |
| **ContentTypesEnabled** | bool |  |
| **CrawlNonDefaultViews** | bool |  |
| **CreatablesInfo** | [CreatablesInfo](#creatablesinfo-class) |  |
| **Created** | DateTime |  |
| **CurrentChangeToken** | [ChangeToken](#changetoken-class) |  |
| **CustomActionElements** | [CustomActionElementCollection](#customactionelementcollection-class) |  |
| **DataSource** | [ListDataSource](#listdatasource-class) |  |
| **DefaultContentApprovalWorkflowId** | Guid |  |
| **DefaultDisplayFormUrl** | string |  |
| **DefaultEditFormUrl** | string |  |
| **DefaultItemOpenInBrowser** | bool |  |
| **DefaultItemOpenUseListSetting** | bool |  |
| **DefaultNewFormUrl** | string |  |
| **DefaultView** | [View](#view-class) |  |
| **DefaultViewPath** | [ResourcePath](#resourcepath-class) |  |
| **DefaultViewUrl** | string |  |
| **Description** | string |  |
| **DescriptionResource** | [UserResource](#userresource-class) |  |
| **Direction** | string |  |
| **DisableCommenting** | bool |  |
| **DisableGridEditing** | bool |  |
| **DocumentReadSecurity** | bool |  |
| **DocumentTemplateUrl** | string |  |
| **DraftVersionVisibility** | [DraftVisibilityType](#draftvisibilitytype-enum) |  |
| **EffectiveBasePermissions** | [BasePermissions](#basepermissions-class) |  |
| **EffectiveBasePermissionsForUI** | [BasePermissions](#basepermissions-class) |  |
| **EnableAssignToEmail** | bool |  |
| **EnableAttachments** | bool |  |
| **EnabledQueryableColumnsDateTime** | DateTime |  |
| **EnableFolderCreation** | bool |  |
| **EnableMinorVersions** | bool |  |
| **EnableModeration** | bool |  |
| **EnableRequestSignOff** | bool |  |
| **EnableVersioning** | bool |  |
| **EntityTypeName** | string |  |
| **EventReceivers** | [EventReceiverDefinitionCollection](#eventreceiverdefinitioncollection-class) |  |
| **ExcludeFromOfflineClient** | bool |  |
| **ExcludeFromOfflineMode** | bool |  |
| **ExemptFromBlockDownloadOfNonViewableFiles** | bool |  |
| **ExtendedSharePointPermissionOfflineDaysForLibrary** | int |  |
| **Fields** | [FieldCollection](#fieldcollection-class) |  |
| **FileSavePostProcessingEnabled** | bool |  |
| **ForceCheckout** | bool |  |
| **Forms** | [FormCollection](#formcollection-class) |  |
| **HasContentAssemblyTemplates** | bool |  |
| **HasCopyMoveRules** | bool |  |
| **HasExternalDataSource** | bool |  |
| **HasFolderColoringFields** | bool |  |
| **HasListBoundContentAssemblyTemplates** | bool |  |
| **Hidden** | bool |  |
| **HighPriorityMediaProcessing** | bool |  |
| **Icon** | string |  |
| **Id** | Guid |  |
| **ImagePath** | [ResourcePath](#resourcepath-class) |  |
| **ImageUrl** | string |  |
| **InformationRightsManagementSettings** | [InformationRightsManagementSettings](#informationrightsmanagementsettings-class) |  |
| **DefaultSensitivityLabelForLibrary** | string |  |
| **SensitivityLabelToEncryptOnDownloadForLibrary** | string |  |
| **IrmEnabled** | bool |  |
| **IrmExpire** | bool |  |
| **IrmReject** | bool |  |
| **IsApplicationList** | bool |  |
| **IsCatalog** | bool |  |
| **IsContributorOwnerEnabled** | bool |  |
| **IsDefaultDocumentLibrary** | bool |  |
| **IsEnterpriseGalleryLibrary** | bool |  |
| **IsPredictionModelApplied** | bool |  |
| **IsPrivate** | bool |  |
| **IsSiteAssetsLibrary** | bool |  |
| **IsSystemList** | bool |  |
| **ItemCount** | int |  |
| **Items** | [ListItemCollection](#listitemcollection-class) |  |
| **LastItemDeletedDate** | DateTime |  |
| **LastItemModifiedDate** | DateTime |  |
| **LastItemUserModifiedDate** | DateTime |  |
| **ListExperienceOptions** | [ListExperience](#listexperience-enum) |  |
| **ListFormCustomized** | bool |  |
| **ListItemEntityTypeFullName** | string |  |
| **ListSchemaVersion** | int |  |
| **MajorVersionLimit** | int |  |
| **MajorWithMinorVersionsLimit** | int |  |
| **MultipleDataList** | bool |  |
| **NoCrawl** | bool |  |
| **OnQuickLaunch** | bool |  |
| **PageRenderType** | [ListPageRenderType](#listpagerendertype-enum) |  |
| **ParentWeb** | [Web](#web-class) |  |
| **ParentWebPath** | [ResourcePath](#resourcepath-class) |  |
| **ParentWebUrl** | string |  |
| **ParserDisabled** | bool |  |
| **ReadSecurity** | int |  |
| **RootFolder** | [Folder](#folder-class) |  |
| **SchemaXml** | string |  |
| **ServerTemplateCanCreateFolders** | bool |  |
| **ShowHiddenFieldsInModernForm** | bool |  |
| **ShowOneTabOnly** | bool |  |
| **TemplateFeatureId** | Guid |  |
| **TemplateTypeId** | string |  |
| **Title** | string |  |
| **TitleResource** | [UserResource](#userresource-class) |  |
| **UserCustomActions** | [UserCustomActionCollection](#usercustomactioncollection-class) |  |
| **ValidationFormula** | string |  |
| **ValidationMessage** | string |  |
| **VersionPolicies** | [VersionPolicyManager](#versionpolicymanager-class) |  |
| **Views** | [ViewCollection](#viewcollection-class) |  |
| **WorkflowAssociations** | [WorkflowAssociationCollection](#workflowassociationcollection-class) |  |
| **WriteSecurity** | int |  |
| **FirstUniqueAncestorSecurableObject** | [SecurableObject](#securableobject-class) |  |
| **HasUniqueRoleAssignments** | bool |  |
| **RoleAssignments** | [RoleAssignmentCollection](#roleassignmentcollection-class) |  |
| **ShieldAddRoleAssignmentPushdown** | bool |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **List(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **AddItem([ListItemCreationInformation](#listitemcreationinformation-class) parameters)** | [ListItem](#listitem-class) |  |
| **AddItemUsingPath([ListItemCreationInformationUsingPath](#listitemcreationinformationusingpath-class) parameters)** | [ListItem](#listitem-class) |  |
| **CAAECreateTempFolder()** | ClientResult<string> |  |
| **CAAERenameFileInTemporaryFolder(string Path, string UpdatedName)** | ClientResult<string> |  |
| **CancelDeleteFileVersions()** | void |  |
| **CopyTemplateAndGetMetadata(string Id)** | ClientResult<[TemplatizationMetaData](#templatizationmetadata-class)> |  |
| **CreateDocument(string fileName, [Folder](#folder-class) targetFolder, [DocumentTemplateType](#documenttemplatetype-enum) templateType)** | [ListItem](#listitem-class) |  |
| **CreateDocumentAndGetEditLink(string fileName, string folderPath, int documentTemplateType, string templateUrl)** | ClientResult<string> |  |
| **CreateDocumentFromCAAETemplate(string ContentTypeName, [DocumentGenerationInfo](#documentgenerationinfo-class) documentGenerationInfo)** | ClientResult<[ContentAssemblyFileInfo](#contentassemblyfileinfo-class)> |  |
| **CreateDocumentFromCAAETemplateV2(string Id, [DocumentGenerationInfo](#documentgenerationinfo-class) documentGenerationInfo)** | ClientResult<[ContentAssemblyFileInfo](#contentassemblyfileinfo-class)> |  |
| **CreateDocumentFromContentAssemblyTemplate(string TemplateUrl, [DocumentGenerationInfo](#documentgenerationinfo-class) documentGenerationInfo)** | ClientResult<[ContentAssemblyFileInfo](#contentassemblyfileinfo-class)> |  |
| **CreateDocumentFromTemplate(string fileName, [Folder](#folder-class) targetFolder, string templateUrl)** | [ListItem](#listitem-class) |  |
| **CreateDocumentFromTemplateBytes(string fileName, [Folder](#folder-class) targetFolder, byte[] templateBytes, string extension)** | [ListItem](#listitem-class) |  |
| **CreateDocumentFromTemplateStream(string fileName, [Folder](#folder-class) targetFolder, string extension, Stream templateStream)** | [ListItem](#listitem-class) |  |
| **CreateDocumentFromTemplateUsingPath([ResourcePath](#resourcepath-class) filePath, [Folder](#folder-class) targetFolder, [ResourcePath](#resourcepath-class) templatePath)** | [ListItem](#listitem-class) |  |
| **CreateDocumentWithDefaultName(string folderPath, string extension)** | ClientResult<string> |  |
| **CreateHVCSItemApprovalRequest([CreateHVCSItemApprovalRequestParameters](#createhvcsitemapprovalrequestparameters-class) createItemRequestPayload)** | ClientResult<string> |  |
| **CreateMappedView([AppViewCreationInfo](#appviewcreationinfo-class) appViewCreationInfo, [VisualizationAppTarget](#visualizationapptarget-enum) visualizationTarget)** | [View](#view-class) |  |
| **CreateSmartTemplateContentTypeAndAddToList(string Name, string Description)** | [ContentType](#contenttype-class) |  |
| **CreateSmartTemplateContentTypeAndAddToListV2(string Name, string Description, string TemplatePath, string Status)** | [ContentType](#contenttype-class) |  |
| **DeleteObject()** | void |  |
| **EnqueueAsyncActionTaskById(Guid id, IDictionary<string, string> parameters)** | ClientResult<bool> |  |
| **GetAsyncActionConfig(Guid id)** | ClientResult<IDictionary<string, string>> |  |
| **GetAsyncActionTaskIds()** | IList<Guid> |  |
| **GetBloomFilter(int startItemId)** | [ListBloomFilter](#listbloomfilter-class) |  |
| **GetBloomFilterWithCustomFields(int listItemStartingID, IList<string> internalFieldNames)** | [ListBloomFilter](#listbloomfilter-class) |  |
| **GetCAAETemplateMetadata(string Name, bool Published)** | ClientResult<[TemplateMetaData](#templatemetadata-class)> |  |
| **GetCAAETemplateMetadataV2(string Id)** | IEnumerable<[PlaceholderV2](#placeholderv2-class)> |  |
| **GetChanges([ChangeQuery](#changequery-class) query)** | [ChangeCollection](#changecollection-class) |  |
| **GetCheckedOutFiles()** | [CheckedOutFileCollection](#checkedoutfilecollection-class) |  |
| **GetContentAssemblyDocumentFieldValues(string DocumentUrl)** | ClientResult<[FieldValuesWithUrl](#fieldvalueswithurl-class)> |  |
| **GetContentAssemblyTemplateFields(string TemplateUrl)** | IEnumerable<[PlaceholderV2](#placeholderv2-class)> |  |
| **GetItemById(string id)** | [ListItem](#listitem-class) |  |
| **GetItemById(int id)** | [ListItem](#listitem-class) |  |
| **GetItemByUniqueId(Guid uniqueId)** | [ListItem](#listitem-class) |  |
| **GetItems([CamlQuery](#camlquery-class) query)** | [ListItemCollection](#listitemcollection-class) |  |
| **GetListDataAsStream(ClientRuntimeContext context, string listFullUrl, [RenderListDataParameters](#renderlistdataparameters-class) parameters, [RenderListDataOverrideParameters](#renderlistdataoverrideparameters-class) overrideParameters)** | ClientResult<Stream> |  |
| **GetListDataFromIDAsStream(ClientRuntimeContext context, Guid docId, string siteRouteKey, [RenderListDataParameters](#renderlistdataparameters-class) parameters, [RenderListDataOverrideParameters](#renderlistdataoverrideparameters-class) overrideParameters, string webId)** | ClientResult<Stream> |  |
| **GetListDataFromIDBySiteIdAsStream(ClientRuntimeContext context, Guid docId, Guid siteId, [RenderListDataParameters](#renderlistdataparameters-class) parameters, [RenderListDataOverrideParameters](#renderlistdataoverrideparameters-class) overrideParameters, string webId)** | ClientResult<Stream> |  |
| **GetLookupFieldChoices(string targetFieldName, string pagingInfo)** | ClientResult<string> |  |
| **GetMappedApp(Guid appId, [VisualizationAppTarget](#visualizationapptarget-enum) visualizationAppTarget)** | [VisualizationAppSynchronizationResult](#visualizationappsynchronizationresult-class) |  |
| **GetMappedApps([VisualizationAppTarget](#visualizationapptarget-enum) visualizationAppTarget)** | [VisualizationAppSynchronizationResult](#visualizationappsynchronizationresult-class) |  |
| **GetOneDriveListDataAsStream(ClientRuntimeContext context, [RenderListDataParameters](#renderlistdataparameters-class) parameters, [RenderListDataOverrideParameters](#renderlistdataoverrideparameters-class) overrideParameters)** | ClientResult<Stream> |  |
| **GetProgressForDeleteFileVersions()** | ClientResult<string> |  |
| **GetProgressForFileVersionExpirationReport(string reportFileUrl)** | ClientResult<string> |  |
| **GetRelatedFields()** | [RelatedFieldCollection](#relatedfieldcollection-class) |  |
| **GetSpecialFolderUrl([SpecialFolderType](#specialfoldertype-enum) type, bool bForceCreate, Guid existingFolderGuid)** | ClientResult<string> |  |
| **GetUserEffectivePermissions(string userName)** | ClientResult<[BasePermissions](#basepermissions-class)> |  |
| **GetView(Guid viewGuid)** | [View](#view-class) |  |
| **IsSyntexAIFeaturesFlightEnabled()** | ClientResult<bool> |  |
| **LockSmartTemplate(string Id)** | ClientResult<[LockFileData](#lockfiledata-class)> |  |
| **MapFieldsToColumnsForModernTemlate([PublishModernTemplatePayload](#publishmoderntemplatepayload-class) payload)** | ClientResult<[ContentAssemblyModernTemplateColumnsMappingInfo](#contentassemblymoderntemplatecolumnsmappinginfo-class)> |  |
| **MapFieldsToColumnsForModernTemplate([PublishModernTemplatePayload](#publishmoderntemplatepayload-class) templatePayload)** | ClientResult<[ContentAssemblyModernTemplateColumnsMappingInfo](#contentassemblymoderntemplatecolumnsmappinginfo-class)> |  |
| **ParseDocumentTemplate(string Name)** | ClientResult<string> |  |
| **PublishMappedView(Guid appId, [VisualizationAppTarget](#visualizationapptarget-enum) visualizationTarget)** | [View](#view-class) |  |
| **PublishSnippet([PublishSnippetPayload](#publishsnippetpayload-class) publishSnippetPayload)** | void |  |
| **PublishTemplateV2([PublishTemplateV2Payload](#publishtemplatev2payload-class) payload)** | void |  |
| **Recycle()** | ClientResult<Guid> |  |
| **RefreshLockSmartTemplate(string Id, string LockId)** | ClientResult<[LockFileData](#lockfiledata-class)> |  |
| **RenderExtendedListFormData(int itemId, string formId, int mode, [RenderListFormDataOptions](#renderlistformdataoptions-enum) options, int cutoffVersion)** | ClientResult<string> |  |
| **RenderListContextMenuData([RenderListContextMenuDataParameters](#renderlistcontextmenudataparameters-class) parameters)** | ClientResult<Stream> |  |
| **RenderListData(string viewXml)** | ClientResult<string> |  |
| **RenderListDataAsStream([RenderListDataParameters](#renderlistdataparameters-class) parameters, [RenderListDataOverrideParameters](#renderlistdataoverrideparameters-class) overrideParameters)** | ClientResult<Stream> |  |
| **RenderListFilterData([RenderListFilterDataParameters](#renderlistfilterdataparameters-class) parameters)** | ClientResult<Stream> |  |
| **RenderListFormData(int itemId, string formId, int mode)** | ClientResult<string> |  |
| **ReserveListItemId()** | ClientResult<int> |  |
| **SaveAsNewView(string oldName, string newName, bool privateView, string uri)** | ClientResult<string> |  |
| **SaveAsTemplate(string strFileName, string strName, string strDescription, bool bSaveData)** | void |  |
| **SearchLookupFieldChoices(string targetFieldName, string beginsWithSearchString, string pagingInfo)** | ClientResult<string> |  |
| **SetContentAssemblyTemplateReadOnly(string Id)** | void |  |
| **SetExemptFromBlockDownloadOfNonViewableFiles(bool value)** | void |  |
| **StartDeleteFileVersions(int deleteOlderThanDays)** | void |  |
| **StartDeleteFileVersionsByMode([FileVersionBatchDeleteParameters](#fileversionbatchdeleteparameters-class) batchDeleteParameters)** | void |  |
| **StartFileVersionExpirationReport(string reportFileUrl)** | void |  |
| **StartRecycle()** | ClientResult<Guid> |  |
| **SyncFlowCallbackUrl(string flowId)** | [FlowSynchronizationResult](#flowsynchronizationresult-class) |  |
| **SyncFlowInstance(Guid flowID)** | [FlowSynchronizationResult](#flowsynchronizationresult-class) |  |
| **SyncFlowInstances(bool retrieveGroupFlows)** | [FlowSynchronizationResult](#flowsynchronizationresult-class) |  |
| **SyncFlowTemplates(string category)** | [FlowSynchronizationResult](#flowsynchronizationresult-class) |  |
| **UnlockSmartTemplate(string Id, string LockId)** | void |  |
| **UnpublishMappedView(Guid appId, [VisualizationAppTarget](#visualizationapptarget-enum) visualizationTarget)** | [View](#view-class) |  |
| **UnsetContentAssemblyTemplateReadOnly(string Id)** | void |  |
| **Update()** | void |  |
| **UpdateCAAETemplate(string Name, [UpdateTemplateInfo](#updatetemplateinfo-class) updateTemplateInfo)** | void |  |
| **UpdateCAAETemplateV2(string Id, [UpdateTemplateInfoV2](#updatetemplateinfov2-class) updateTemplateInfo)** | void |  |
| **UpdateContentAssemblyDocument(string TemplateUrl, IList<[ContentAssemblyFormAnswer](#contentassemblyformanswer-class)> contentAssemblyFormAnswers)** | ClientResult<[ContentAssemblyFileInfo](#contentassemblyfileinfo-class)> |  |
| **ValidateAppName(string appDisplayName)** | [VisualizationAppSynchronizationResult](#visualizationappsynchronizationresult-class) |  |
## ListBloomFilter Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **BloomFilterSize** | int |  |
| **FalsePositiveRate** | double |  |
| **HashedValueSet** | IList<string> |  |
| **IndexMap** | IList<int> |  |
| **ItemProcessedCount** | int |  |
| **K** | int |  |
| **LastListItemIdProcessed** | int |  |
| **MaxItemCount** | int |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ListBloomFilter(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ListBloomFilterPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **BloomFilterSize** | string |  |
| **FalsePositiveRate** | string |  |
| **HashedValueSet** | string |  |
| **IndexMap** | string |  |
| **ItemProcessedCount** | string |  |
| **K** | string |  |
| **LastListItemIdProcessed** | string |  |
| **MaxItemCount** | string |  |
## ListCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[List](#list-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **ListCollectionPosition** | [ListCollectionPosition](#listcollectionposition-class) |  |
| **Item** | [List](#list-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ListCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Add([ListCreationInformation](#listcreationinformation-class) parameters)** | [List](#list-class) |  |
| **EnsureClientRenderedSitePagesLibrary()** | [List](#list-class) |  |
| **EnsureSiteAssetsLibrary()** | [List](#list-class) |  |
| **EnsureSitePagesLibrary()** | [List](#list-class) |  |
| **GetById(Guid id)** | [List](#list-class) |  |
| **GetByTitle(string title)** | [List](#list-class) |  |
## ListCollectionPosition Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **PagingInfo** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ListCollectionPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **ListCollectionPosition** | string |  |
## ListCreationInformation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CustomSchemaXml** | string |  |
| **DataSourceProperties** | IDictionary<string, string> |  |
| **Description** | string |  |
| **DocumentTemplateType** | int |  |
| **ListTemplate** | [ListTemplate](#listtemplate-class) |  |
| **QuickLaunchOption** | [QuickLaunchOptions](#quicklaunchoptions-enum) |  |
| **TemplateFeatureId** | Guid |  |
| **TemplateType** | int |  |
| **Title** | string |  |
| **Url** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ListDataSource Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Properties** | IDictionary<string, string> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ListDataValidationExceptionValue Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FieldFailures** | IList<[ListDataValidationFailure](#listdatavalidationfailure-class)> |  |
| **ItemFailure** | [ListDataValidationFailure](#listdatavalidationfailure-class) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ListDataValidationFailure Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DisplayName** | string |  |
| **Message** | string |  |
| **Name** | string |  |
| **Reason** | [ListDataValidationFailureReason](#listdatavalidationfailurereason-enum) |  |
| **ValidationType** | [ListDataValidationType](#listdatavalidationtype-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ListDataValidationFailureReason Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **DataFailure** |  |
| **FormulaError** |  |
## ListDataValidationType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **UserFormulaField** |  |
| **UserFormulaItem** |  |
| **RequiredField** |  |
| **ChoiceField** |  |
| **MinMaxField** |  |
| **TextField** |  |
## ListExperience Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Auto** |  |
| **NewExperience** |  |
| **ClassicExperience** |  |
## ListForm Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **HasSourceField** | bool |  |
| **Id** | string |  |
| **SchemaJSON** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ListFormsAPI Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ListFormsAPI(ClientRuntimeContext context)** |  |
| **ListFormsAPI(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ListHomeItem Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **color** | string |  |
| **icon** | string |  |
| **isDefaultDocumentLibrary** | bool |  |
| **isDocLib** | bool |  |
| **listId** | string |  |
| **listUrl** | string |  |
| **siteAcronym** | string |  |
| **siteColor** | string |  |
| **siteIconUrl** | string |  |
| **siteId** | string |  |
| **siteTitle** | string |  |
| **siteUrl** | string |  |
| **title** | string |  |
| **webId** | string |  |
| **webTemplateConfiguration** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ListHomeItem2 Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **color** | string |  |
| **createdByName** | string |  |
| **createdByUpn** | string |  |
| **createdDate** | string |  |
| **icon** | string |  |
| **lastModifiedDate** | string |  |
| **lastViewDate** | string |  |
| **lastviewDateTime** | string |  |
| **listId** | string |  |
| **listTitle** | string |  |
| **listUrl** | string |  |
| **listViewCounts** | IEnumerable<[CountByDate](#countbydate-class)> |  |
| **shouldRemove** | bool |  |
| **siteColor** | string |  |
| **siteId** | string |  |
| **siteTitle** | string |  |
| **siteUrl** | string |  |
| **TemplateTypeId** | string |  |
| **webId** | string |  |
| **webTemplateConfiguration** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ListHomeItem2(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ListHomeItem2PropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **color** | string |  |
| **createdByName** | string |  |
| **createdByUpn** | string |  |
| **createdDate** | string |  |
| **icon** | string |  |
| **lastModifiedDate** | string |  |
| **lastViewDate** | string |  |
| **lastviewDateTime** | string |  |
| **listId** | string |  |
| **listTitle** | string |  |
| **listUrl** | string |  |
| **listViewCounts** | string |  |
| **shouldRemove** | string |  |
| **siteColor** | string |  |
| **siteId** | string |  |
| **siteTitle** | string |  |
| **siteUrl** | string |  |
| **TemplateTypeId** | string |  |
| **webId** | string |  |
| **webTemplateConfiguration** | string |  |
## ListHomeItemCollection Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetListHomeItems(ClientRuntimeContext context, int sortBy)** | ClientResult<Stream> |  |
| **GetListHomeItemsWithPageContextInfo(ClientRuntimeContext context, int sortBy)** | ClientResult<Stream> |  |
| **GetListHomePersonalLists(ClientRuntimeContext context, int sortBy, string templateTypeId)** | ClientObjectList<[ListHomeItem2](#listhomeitem2-class)> |  |
| **GetRecommendLists(ClientRuntimeContext context)** | ClientResult<string> |  |
| **RemoveRecentLists(ClientRuntimeContext context, string recentListsJson)** | void |  |
| **RemoveRecommendLists(ClientRuntimeContext context, string recommendListsJson)** | void |  |
## ListItem Class

Namespace: Microsoft.SharePoint.Client

Base class: [SecurableObject](#securableobject-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **FieldValues** | Dictionary<string, Object> |  |
| **Item** | Object |  |
| **AttachmentFiles** | [AttachmentCollection](#attachmentcollection-class) |  |
| **CommentsDisabled** | bool |  |
| **CommentsDisabledScope** | [CommentsDisabledScope](#commentsdisabledscope-enum) |  |
| **ComplianceInfo** | [ListItemComplianceInfo](#listitemcomplianceinfo-class) |  |
| **ContentType** | [ContentType](#contenttype-class) |  |
| **DisplayName** | string |  |
| **GetDlpPolicyTip** | [DlpPolicyTip](#dlppolicytip-class) |  |
| **EffectiveBasePermissions** | [BasePermissions](#basepermissions-class) |  |
| **EffectiveBasePermissionsForUI** | [BasePermissions](#basepermissions-class) |  |
| **FieldValuesAsHtml** | [FieldStringValues](#fieldstringvalues-class) |  |
| **FieldValuesAsText** | [FieldStringValues](#fieldstringvalues-class) |  |
| **FieldValuesForEdit** | [FieldStringValues](#fieldstringvalues-class) |  |
| **File** | [File](#file-class) |  |
| **FileSystemObjectType** | [FileSystemObjectType](#filesystemobjecttype-enum) |  |
| **Folder** | [Folder](#folder-class) |  |
| **IconOverlay** | string |  |
| **Id** | int |  |
| **ParentList** | [List](#list-class) |  |
| **Properties** | [PropertyValues](#propertyvalues-class) |  |
| **ServerRedirectedEmbedUri** | string |  |
| **ServerRedirectedEmbedUrl** | string |  |
| **Client_Title** | string |  |
| **Versions** | [ListItemVersionCollection](#listitemversioncollection-class) |  |
| **FirstUniqueAncestorSecurableObject** | [SecurableObject](#securableobject-class) |  |
| **HasUniqueRoleAssignments** | bool |  |
| **RoleAssignments** | [RoleAssignmentCollection](#roleassignmentcollection-class) |  |
| **ShieldAddRoleAssignmentPushdown** | bool |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ListItem(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **DeleteObject()** | void |  |
| **DeleteWithParameters([ListItemDeleteParameters](#listitemdeleteparameters-class) parameters)** | void |  |
| **GetChanges([ChangeQuery](#changequery-class) query)** | [ChangeCollection](#changecollection-class) |  |
| **GetUserEffectivePermissions(string userName)** | ClientResult<[BasePermissions](#basepermissions-class)> |  |
| **GetVersionById(int versionId)** | [ListItemVersion](#listitemversion-class) |  |
| **GetVersions([GetListItemVersionsParameters](#getlistitemversionsparameters-class) getVersionsParams)** | [ListItemVersionCollection](#listitemversioncollection-class) |  |
| **GetWOPIFrameUrl([SPWOPIFrameAction](#spwopiframeaction-enum) action)** | ClientResult<string> |  |
| **MediaServiceUpdate([MediaServiceUpdateParameters](#mediaserviceupdateparameters-class) parameters)** | void |  |
| **MediaServiceUpdateV2([MediaServiceUpdateParameters](#mediaserviceupdateparameters-class) parameters, bool eventFiringEnabled)** | void |  |
| **OverridePolicyTip([PolicyTipUserAction](#policytipuseraction-enum) userAction, string justification)** | ClientResult<[PolicyTipUserActionResult](#policytipuseractionresult-enum)> |  |
| **ParseAndSetFieldValue(string fieldName, string value)** | void |  |
| **Recycle()** | ClientResult<Guid> |  |
| **RecycleWithParameters([ListItemDeleteParameters](#listitemdeleteparameters-class) parameters)** | ClientResult<Guid> |  |
| **RefreshLoad()** | void |  |
| **SetCommentsDisabled(bool value)** | void |  |
| **SetComplianceTag(string complianceTag, bool isTagPolicyHold, bool isTagPolicyRecord, bool isEventBasedTag, bool isTagSuperLock, bool isUnlockedAsDefault)** | void |  |
| **SetComplianceTagV2(string complianceTag, bool isTagPolicyHold, bool isTagPolicyRecord, bool isEventBasedTag, bool isTagSuperLock, bool isUnlockedAsDefault, bool doNotEnforceTagPolicyHoldForVersions)** | void |  |
| **SetComplianceTagWithExplicitMetasUpdate(string complianceTag, int complianceFlags, DateTime complianceTagWrittenTime, string userEmailAddress)** | void |  |
| **SetComplianceTagWithHold(string complianceTag)** | void |  |
| **SetComplianceTagWithMetaInfo(string complianceTag, bool blockDelete, bool blockEdit, DateTime complianceTagWrittenTime, string userEmailAddress, bool isTagSuperLock, bool isRecordUnlockedAsDefault)** | void |  |
| **SetComplianceTagWithNoHold(string complianceTag)** | void |  |
| **SetComplianceTagWithRecord(string complianceTag)** | void |  |
| **SystemUpdate()** | void |  |
| **Update()** | void |  |
| **UpdateEx([ListItemUpdateParameters](#listitemupdateparameters-class) parameters)** | void |  |
| **UpdateOverwriteVersion()** | void |  |
| **ValidateUpdateFetchListItem(IList<[ListItemFormUpdateValue](#listitemformupdatevalue-class)> formValues, bool bNewDocumentUpdate, string checkInComment, bool datesInUTC, bool numberInInvariantCulture, string View, string RootFolder)** | ClientResult<[ListItemUpdateResults](#listitemupdateresults-class)> |  |
| **ValidateUpdateFetchListItemInFolder(IList<[ListItemFormUpdateValue](#listitemformupdatevalue-class)> formValues, bool bNewDocumentUpdate, string checkInComment, bool datesInUTC, bool numberInInvariantCulture, string rootFolder)** | ClientResult<[ListItemUpdateResults](#listitemupdateresults-class)> |  |
| **ValidateUpdateListItem(IList<[ListItemFormUpdateValue](#listitemformupdatevalue-class)> formValues, bool bNewDocumentUpdate, string checkInComment, bool datesInUTC, bool numberInInvariantCulture, string sharedLockId)** | IList<[ListItemFormUpdateValue](#listitemformupdatevalue-class)> |  |
## ListItemCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[ListItem](#listitem-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **ListItemCollectionPosition** | [ListItemCollectionPosition](#listitemcollectionposition-class) |  |
| **Item** | [ListItem](#listitem-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ListItemCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetById(string id)** | [ListItem](#listitem-class) |  |
| **GetById(int id)** | [ListItem](#listitem-class) |  |
## ListItemCollectionPosition Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **PagingInfo** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ListItemCollectionPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **ListItemCollectionPosition** | string |  |
## ListItemComplianceInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ComplianceTag** | string |  |
| **DoNotEnforceTagPolicyHoldForVersions** | bool |  |
| **TagPolicyEventBased** | bool |  |
| **TagPolicyHold** | bool |  |
| **TagPolicyRecord** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ListItemCreationInformation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FolderUrl** | string |  |
| **LeafName** | string |  |
| **UnderlyingObjectType** | [FileSystemObjectType](#filesystemobjecttype-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ListItemCreationInformationUsingPath Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FolderPath** | [ResourcePath](#resourcepath-class) |  |
| **LeafName** | [ResourcePath](#resourcepath-class) |  |
| **UnderlyingObjectType** | [FileSystemObjectType](#filesystemobjecttype-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ListItemDeleteParameters Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **BypassSharedLock** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ListItemEntityCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[ListItem](#listitem-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [ListItem](#listitem-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ListItemEntityCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ListItemFormUpdateValue Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ErrorCode** | int |  |
| **ErrorMessage** | string |  |
| **FieldName** | string |  |
| **FieldValue** | string |  |
| **HasException** | bool |  |
| **ItemId** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ListItemObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AttachmentFiles** | string |  |
| **ContentType** | string |  |
| **GetDlpPolicyTip** | string |  |
| **FieldValuesAsHtml** | string |  |
| **FieldValuesAsText** | string |  |
| **FieldValuesForEdit** | string |  |
| **File** | string |  |
| **Folder** | string |  |
| **ParentList** | string |  |
| **Properties** | string |  |
| **Versions** | string |  |
## ListItemPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **CommentsDisabled** | string |  |
| **CommentsDisabledScope** | string |  |
| **ComplianceInfo** | string |  |
| **DisplayName** | string |  |
| **EffectiveBasePermissions** | string |  |
| **EffectiveBasePermissionsForUI** | string |  |
| **FileSystemObjectType** | string |  |
| **IconOverlay** | string |  |
| **Id** | string |  |
| **ServerRedirectedEmbedUri** | string |  |
| **ServerRedirectedEmbedUrl** | string |  |
| **Client_Title** | string |  |
## ListItemUpdateParameters Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **BypassQuotaCheck** | bool |  |
| **BypassSharedLock** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ListItemUpdateResults Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **UpdatedData** | string |  |
| **UpdateResults** | IList<[ListItemFormUpdateValue](#listitemformupdatevalue-class)> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ListItemUrlType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **DirectUrl** |  |
| **OfficeClientUrl** |  |
| **OfficeOnlineViewUrl** |  |
| **OfficeClientViewUrl** |  |
## ListItemVersion Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FieldValues** | Dictionary<string, Object> |  |
| **Item** | Object |  |
| **Changes** | IEnumerable<[SPListItemVersionChange](#splistitemversionchange-class)> |  |
| **Created** | DateTime |  |
| **CreatedBy** | [User](#user-class) |  |
| **Fields** | [FieldCollection](#fieldcollection-class) |  |
| **FileVersion** | [FileVersion](#fileversion-class) |  |
| **IsCurrentVersion** | bool |  |
| **VersionId** | int |  |
| **VersionLabel** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ListItemVersion(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **DeleteObject()** | void |  |
| **Recycle()** | void |  |
| **RefreshLoad()** | void |  |
## ListItemVersionCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[ListItemVersion](#listitemversion-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **ListItemVersionCollectionPosition** | [ListItemVersionCollectionPosition](#listitemversioncollectionposition-class) |  |
| **Item** | [ListItemVersion](#listitemversion-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ListItemVersionCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetById(int versionId)** | [ListItemVersion](#listitemversion-class) |  |
## ListItemVersionCollectionPosition Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **PagingInfo** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ListItemVersionCollectionPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **ListItemVersionCollectionPosition** | string |  |
## ListItemVersionObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **CreatedBy** | string |  |
| **Fields** | string |  |
| **FileVersion** | string |  |
## ListItemVersionPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Changes** | string |  |
| **Created** | string |  |
| **IsCurrentVersion** | string |  |
| **VersionId** | string |  |
| **VersionLabel** | string |  |
## ListObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Author** | string |  |
| **ContentTypes** | string |  |
| **CreatablesInfo** | string |  |
| **DefaultView** | string |  |
| **DescriptionResource** | string |  |
| **EventReceivers** | string |  |
| **Fields** | string |  |
| **Forms** | string |  |
| **InformationRightsManagementSettings** | string |  |
| **Items** | string |  |
| **ParentWeb** | string |  |
| **RootFolder** | string |  |
| **TitleResource** | string |  |
| **UserCustomActions** | string |  |
| **VersionPolicies** | string |  |
| **Views** | string |  |
| **WorkflowAssociations** | string |  |
## ListPageRenderType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Undefined** |  |
| **MultipeWePart** |  |
| **JSLinkCustomization** |  |
| **XslLinkCustomization** |  |
| **NoSPList** |  |
| **HasBusinessDataField** |  |
| **HasTaskOutcomeField** |  |
| **HasPublishingfield** |  |
| **HasGeolocationField** |  |
| **HasCustomActionWithCode** |  |
| **HasMetadataNavFeature** |  |
| **SpecialViewType** |  |
| **ListTypeNoSupportForModernMode** |  |
| **AnonymousUser** |  |
| **ListSettingOff** |  |
| **SiteSettingOff** |  |
| **WebSettingOff** |  |
| **TenantSettingOff** |  |
| **CustomizedForm** |  |
| **DocLibNewForm** |  |
| **UnsupportedFieldTypeInForm** |  |
| **InvalidFieldTypeInForm** |  |
| **InvalidControModeInForm** |  |
| **CustomizedPage** |  |
| **ListTemplateNotSupported** |  |
| **WikiPage** |  |
| **DropOffLibrary** |  |
| **IsUnghosted** |  |
| **Modern** |  |
## ListPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AdditionalUXProperties** | string |  |
| **AllowContentTypes** | string |  |
| **AllowDeletion** | string |  |
| **BaseTemplate** | string |  |
| **BaseType** | string |  |
| **BrowserFileHandling** | string |  |
| **Color** | string |  |
| **ContentTypesEnabled** | string |  |
| **CrawlNonDefaultViews** | string |  |
| **Created** | string |  |
| **CurrentChangeToken** | string |  |
| **CustomActionElements** | string |  |
| **DataSource** | string |  |
| **DefaultContentApprovalWorkflowId** | string |  |
| **DefaultDisplayFormUrl** | string |  |
| **DefaultEditFormUrl** | string |  |
| **DefaultItemOpenInBrowser** | string |  |
| **DefaultItemOpenUseListSetting** | string |  |
| **DefaultNewFormUrl** | string |  |
| **DefaultViewPath** | string |  |
| **DefaultViewUrl** | string |  |
| **Description** | string |  |
| **Direction** | string |  |
| **DisableCommenting** | string |  |
| **DisableGridEditing** | string |  |
| **DocumentReadSecurity** | string |  |
| **DocumentTemplateUrl** | string |  |
| **DraftVersionVisibility** | string |  |
| **EffectiveBasePermissions** | string |  |
| **EffectiveBasePermissionsForUI** | string |  |
| **EnableAssignToEmail** | string |  |
| **EnableAttachments** | string |  |
| **EnabledQueryableColumnsDateTime** | string |  |
| **EnableFolderCreation** | string |  |
| **EnableMinorVersions** | string |  |
| **EnableModeration** | string |  |
| **EnableRequestSignOff** | string |  |
| **EnableVersioning** | string |  |
| **EntityTypeName** | string |  |
| **ExcludeFromOfflineClient** | string |  |
| **ExcludeFromOfflineMode** | string |  |
| **ExemptFromBlockDownloadOfNonViewableFiles** | string |  |
| **ExtendedSharePointPermissionOfflineDaysForLibrary** | string |  |
| **FileSavePostProcessingEnabled** | string |  |
| **ForceCheckout** | string |  |
| **HasContentAssemblyTemplates** | string |  |
| **HasCopyMoveRules** | string |  |
| **HasExternalDataSource** | string |  |
| **HasFolderColoringFields** | string |  |
| **HasListBoundContentAssemblyTemplates** | string |  |
| **Hidden** | string |  |
| **HighPriorityMediaProcessing** | string |  |
| **Icon** | string |  |
| **Id** | string |  |
| **ImagePath** | string |  |
| **ImageUrl** | string |  |
| **DefaultSensitivityLabelForLibrary** | string |  |
| **SensitivityLabelToEncryptOnDownloadForLibrary** | string |  |
| **IrmEnabled** | string |  |
| **IrmExpire** | string |  |
| **IrmReject** | string |  |
| **IsApplicationList** | string |  |
| **IsCatalog** | string |  |
| **IsContributorOwnerEnabled** | string |  |
| **IsDefaultDocumentLibrary** | string |  |
| **IsEnterpriseGalleryLibrary** | string |  |
| **IsPredictionModelApplied** | string |  |
| **IsPrivate** | string |  |
| **IsSiteAssetsLibrary** | string |  |
| **IsSystemList** | string |  |
| **ItemCount** | string |  |
| **LastItemDeletedDate** | string |  |
| **LastItemModifiedDate** | string |  |
| **LastItemUserModifiedDate** | string |  |
| **ListExperienceOptions** | string |  |
| **ListFormCustomized** | string |  |
| **ListItemEntityTypeFullName** | string |  |
| **ListSchemaVersion** | string |  |
| **MajorVersionLimit** | string |  |
| **MajorWithMinorVersionsLimit** | string |  |
| **MultipleDataList** | string |  |
| **NoCrawl** | string |  |
| **OnQuickLaunch** | string |  |
| **PageRenderType** | string |  |
| **ParentWebPath** | string |  |
| **ParentWebUrl** | string |  |
| **ParserDisabled** | string |  |
| **ReadSecurity** | string |  |
| **SchemaXml** | string |  |
| **ServerTemplateCanCreateFolders** | string |  |
| **ShowHiddenFieldsInModernForm** | string |  |
| **ShowOneTabOnly** | string |  |
| **TemplateFeatureId** | string |  |
| **TemplateTypeId** | string |  |
| **Title** | string |  |
| **ValidationFormula** | string |  |
| **ValidationMessage** | string |  |
| **WriteSecurity** | string |  |
## ListTemplate Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AllowsFolderCreation** | bool |  |
| **BaseType** | [BaseType](#basetype-enum) |  |
| **Description** | string |  |
| **FeatureId** | Guid |  |
| **Hidden** | bool |  |
| **ImageUrl** | string |  |
| **InternalName** | string |  |
| **IsCustomTemplate** | bool |  |
| **Name** | string |  |
| **OnQuickLaunch** | bool |  |
| **ListTemplateTypeKind** | int |  |
| **Unique** | bool |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ListTemplate(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetGlobalSchemaXml()** | ClientResult<Stream> |  |
## ListTemplateCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[ListTemplate](#listtemplate-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [ListTemplate](#listtemplate-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ListTemplateCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetByName(string name)** | [ListTemplate](#listtemplate-class) |  |
## ListTemplatePropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AllowsFolderCreation** | string |  |
| **BaseType** | string |  |
| **Description** | string |  |
| **FeatureId** | string |  |
| **Hidden** | string |  |
| **ImageUrl** | string |  |
| **InternalName** | string |  |
| **IsCustomTemplate** | string |  |
| **Name** | string |  |
| **OnQuickLaunch** | string |  |
| **ListTemplateTypeKind** | string |  |
| **Unique** | string |  |
## ListTemplateType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **NoListTemplate** |  |
| **GenericList** |  |
| **DocumentLibrary** |  |
| **Survey** |  |
| **Links** |  |
| **Announcements** |  |
| **Contacts** |  |
| **Events** |  |
| **Tasks** |  |
| **DiscussionBoard** |  |
| **PictureLibrary** |  |
| **DataSources** |  |
| **WebTemplateCatalog** |  |
| **UserInformation** |  |
| **WebPartCatalog** |  |
| **ListTemplateCatalog** |  |
| **XMLForm** |  |
| **MasterPageCatalog** |  |
| **NoCodeWorkflows** |  |
| **WorkflowProcess** |  |
| **WebPageLibrary** |  |
| **CustomGrid** |  |
| **SolutionCatalog** |  |
| **NoCodePublic** |  |
| **ThemeCatalog** |  |
| **DesignCatalog** |  |
| **AppDataCatalog** |  |
| **AppFilesCatalog** |  |
| **DataConnectionLibrary** |  |
| **WorkflowHistory** |  |
| **GanttTasks** |  |
| **HelpLibrary** |  |
| **AccessRequest** |  |
| **PromotedLinks** |  |
| **TasksWithTimelineAndHierarchy** |  |
| **MaintenanceLogs** |  |
| **Meetings** |  |
| **Agenda** |  |
| **MeetingUser** |  |
| **Decision** |  |
| **MeetingObjective** |  |
| **TextBox** |  |
| **ThingsToBring** |  |
| **HomePageLibrary** |  |
| **Posts** |  |
| **Comments** |  |
| **Categories** |  |
| **Facility** |  |
| **Whereabouts** |  |
| **CallTrack** |  |
| **Circulation** |  |
| **Timecard** |  |
| **Holidays** |  |
| **IMEDic** |  |
| **ExternalList** |  |
| **MySiteDocumentLibrary** |  |
| **IssueTracking** |  |
| **AdminTasks** |  |
| **HealthRules** |  |
| **HealthReports** |  |
| **DeveloperSiteDraftApps** |  |
| **RecordCenterRecordLibrary** |  |
| **PreservationHold** |  |
| **ContentCenterModelLibrary** |  |
| **ContentCenterPrimeLibrary** |  |
| **ContentCenterSampleLibrary** |  |
| **AccessApp** |  |
| **AlchemyMobileForm** |  |
| **AlchemyApprovalWorkflow** |  |
| **SharingLinks** |  |
| **HashtagStore** |  |
| **RecipesTable** |  |
| **FormulasTable** |  |
| **WebTemplateExtensionsList** |  |
| **TemplatesTable** |  |
| **MissingLinksList** |  |
| **ItemReferenceCollection** |  |
| **ItemReferenceReference** |  |
| **ItemReferenceReferenceCollection** |  |
| **ModernTemplateLibrary** |  |
| **SnippetLibrary** |  |
| **FieldLibrary** |  |
| **AgreementLibrary** |  |
| **SmartWikiLibrary** |  |
| **InvalidType** |  |
## LockFileData Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **lockExpireTimeStamp** | DateTime |  |
| **lockId** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## LogoAlignment Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Left** |  |
| **Middle** |  |
| **Right** |  |
## MachineLearningSampleMeta Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ExtractedText** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## MainLinkDetails Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Audience** | [MainLinkAudience](#mainlinkaudience-enum) |  |
| **effectiveAudience** | [MainLinkAudience](#mainlinkaudience-enum) |  |
| **effectiveRole** | [Role](#role-enum) |  |
| **Role** | [Role](#role-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ManageChannelCapabilitiesRequest Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ChannelCapabilities** | [SPTeamChannelCapabilities](#spteamchannelcapabilities-class) |  |
| **SiteId** | Guid |  |
| **TeamsChannelType** | [SPTeamsChannelType](#spteamschanneltype-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## MediaServiceUpdateParameters Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AgreementClauses** | string |  |
| **AgreementResults** | [SPAgreementResults](#spagreementresults-class) |  |
| **AIPLabelExtractionStatus** | [SPAIPLabelExtractionStatus](#spaiplabelextractionstatus-enum) |  |
| **ChiSquareDistribution** | string |  |
| **ClassificationResult** | [ClassificationResult](#classificationresult-class) |  |
| **ContentVersion** | int |  |
| **DigitalSignatureProvider** | string |  |
| **Entropy** | string |  |
| **ETag** | string |  |
| **FieldValues** | IDictionary<string, string> |  |
| **GeneratedSnippetShortInstructions** | string |  |
| **HasDigitalSignature** | string |  |
| **IsLowPriorityRequest** | bool |  |
| **IsMediaServiceRequest** | bool |  |
| **MachineLearningSampleMeta** | [MachineLearningSampleMeta](#machinelearningsamplemeta-class) |  |
| **MediaLengthInSeconds** | int |  |
| **MediaServiceAutoKeyPoints** | string |  |
| **MediaServiceAutoTags** | string |  |
| **MediaServiceBillingMetadata** | string |  |
| **MediaServiceDateTaken** | string |  |
| **MediaServiceDocTags** | string |  |
| **MediaServiceEventHashCode** | string |  |
| **MediaServiceFastMetadata** | string |  |
| **MediaServiceGenerationTime** | string |  |
| **MediaServiceImageHeight** | int |  |
| **MediaServiceImageTags** | string |  |
| **MediaServiceImageWidth** | int |  |
| **MediaServiceKeyPoints** | string |  |
| **MediaServiceLocation** | string |  |
| **MediaServiceMetadata** | string |  |
| **MediaServiceObjectDetectorVersions** | string |  |
| **MediaServiceOCR** | string |  |
| **MediaServicePhotoCategory** | string |  |
| **MediaServiceProtectionKey** | string |  |
| **MediaServiceSearchProperties** | string |  |
| **MediaServiceSystemTags** | string |  |
| **MediaServiceTranscript** | string |  |
| **MonteCarloApproximation** | string |  |
| **SensitivityLabel** | string |  |
| **SensitivityLabelAssignmentMethod** | [SPSensivityLabelAssignmentMethod](#spsensivitylabelassignmentmethod-enum) |  |
| **SkipSearchReindex** | bool |  |
| **TranslatedLang** | string |  |
| **VirusInfo** | string |  |
| **VirusStatus** | string |  |
| **XTenantLabelInfo** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## MicroServiceManager Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **MicroServiceManager(ClientRuntimeContext context)** |  |
| **MicroServiceManager(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **AddMicroserviceWorkItem(byte[] payLoad, int minutes, [MicroServiceWorkItemProperties](#microserviceworkitemproperties-class) properties)** | ClientResult<Guid> |  |
| **DeleteMicroserviceWorkItem(Guid workItemId)** | ClientResult<bool> |  |
| **DeleteMicroserviceWorkItemByContentDbId(Guid contentDatabaseId, Guid siteId, Guid workItemId)** | ClientResult<bool> |  |
## MicroServiceUtilities Class

Namespace: Microsoft.SharePoint.Client



## MicroServiceWorkItemAuthCryptoProvider Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## MicroServiceWorkItemProperties Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ApiPath** | string |  |
| **CustomProperties** | IDictionary<string, Object> |  |
| **HttpHeaders** | IDictionary<string, string> |  |
| **MicroServiceName** | string |  |
| **RequestType** | [RequestType](#requesttype-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## MigrationJobProgress Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Logs** | IList<string> |  |
| **NextToken** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## MigrationJobState Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Queued** |  |
| **Processing** |  |
## MigrationNameConflictBehavior Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Fail** |  |
| **Replace** |  |
| **Rename** |  |
## MobileSettings Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **tabs** | IList<[TabItem](#tabitem-class)> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ModernizeHomepageResult Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CanModernizeHomepage** | bool |  |
| **Reason** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ModernizeHomepageResult(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ModernizeHomepageResultPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **CanModernizeHomepage** | string |  |
| **Reason** | string |  |
## MountedFolderInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FolderUrl** | string |  |
| **HasEditPermission** | bool |  |
| **ItemId** | int |  |
| **ListTemplateType** | [ListTemplateType](#listtemplatetype-enum) |  |
| **ListViewUrl** | string |  |
| **WebUrl** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **MountedFolderInfo(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## MountedFolderInfoPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **FolderUrl** | string |  |
| **HasEditPermission** | string |  |
| **ItemId** | string |  |
| **ListTemplateType** | string |  |
| **ListViewUrl** | string |  |
| **WebUrl** | string |  |
## MountPoint Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **CreateMountPoint(ClientRuntimeContext context, [Folder](#folder-class) folder, string name, Guid targetSiteId, Guid targetWebId, Guid targetUniqueId)** | void |  |
| **GetMountedFolderInfo(ClientRuntimeContext context, Guid targetSiteId, Guid targetWebId, Guid targetUniqueId)** | [MountedFolderInfo](#mountedfolderinfo-class) |  |
| **GetMountedFolderUrls(ClientRuntimeContext context, [List](#list-class) list)** | IEnumerable<string> |  |
## MountPointInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Name** | string |  |
| **RedirectUrl** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **MountPointInfo(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## MountPointInfoPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Name** | string |  |
| **RedirectUrl** | string |  |
## MoveCopyOptions Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **KeepBoth** | bool |  |
| **ResetAuthorAndCreatedOnCopy** | bool |  |
| **RetainEditorAndModifiedOnMove** | bool |  |
| **ShouldBypassSharedLocks** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## MoveCopyUtil Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **CopyFile(ClientRuntimeContext context, string srcUrl, string destUrl, bool overwrite, [MoveCopyOptions](#movecopyoptions-class) options)** | void |  |
| **CopyFileByPath(ClientRuntimeContext context, [ResourcePath](#resourcepath-class) srcPath, [ResourcePath](#resourcepath-class) destPath, bool overwrite, [MoveCopyOptions](#movecopyoptions-class) options)** | void |  |
| **CopyFolder(ClientRuntimeContext context, string srcUrl, string destUrl, [MoveCopyOptions](#movecopyoptions-class) options)** | ClientResult<Guid> |  |
| **CopyFolderByPath(ClientRuntimeContext context, [ResourcePath](#resourcepath-class) srcPath, [ResourcePath](#resourcepath-class) destPath, [MoveCopyOptions](#movecopyoptions-class) options)** | ClientResult<Guid> |  |
| **MoveFile(ClientRuntimeContext context, string srcUrl, string destUrl, bool overwrite, [MoveCopyOptions](#movecopyoptions-class) options)** | void |  |
| **MoveFileByPath(ClientRuntimeContext context, [ResourcePath](#resourcepath-class) srcPath, [ResourcePath](#resourcepath-class) destPath, bool overwrite, [MoveCopyOptions](#movecopyoptions-class) options)** | void |  |
| **MoveFolder(ClientRuntimeContext context, string srcUrl, string destUrl, [MoveCopyOptions](#movecopyoptions-class) options)** | void |  |
| **MoveFolderByPath(ClientRuntimeContext context, [ResourcePath](#resourcepath-class) srcPath, [ResourcePath](#resourcepath-class) destPath, [MoveCopyOptions](#movecopyoptions-class) options)** | void |  |
## MoveOperations Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Overwrite** |  |
| **AllowBrokenThickets** |  |
| **BypassApprovePermission** |  |
| **BypassSharedLock** |  |
| **RetainEditorAndModifiedOnMove** |  |
| **BypassRenameActivity** |  |
| **SuppressChangeDirtyEvent** |  |
## MultiGeoCopyParameters Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **binaryPayload** | byte[] |  |
| **jobId** | Guid |  |
| **userId** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## Navigation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **QuickLaunch** | [NavigationNodeCollection](#navigationnodecollection-class) |  |
| **TopNavigationBar** | [NavigationNodeCollection](#navigationnodecollection-class) |  |
| **UseShared** | bool |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **Navigation(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetNodeById(int id)** | [NavigationNode](#navigationnode-class) |  |
## NavigationNode Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AudienceIds** | IList<Guid> |  |
| **Children** | [NavigationNodeCollection](#navigationnodecollection-class) |  |
| **CurrentLCID** | int |  |
| **Id** | int |  |
| **IsDocLib** | bool |  |
| **IsExternal** | bool |  |
| **IsVisible** | bool |  |
| **ListTemplateType** | [ListTemplateType](#listtemplatetype-enum) |  |
| **Title** | string |  |
| **TitleResource** | [UserResource](#userresource-class) |  |
| **Url** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **NavigationNode(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **DeleteObject()** | void |  |
| **Update()** | void |  |
## NavigationNodeCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[NavigationNode](#navigationnode-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [NavigationNode](#navigationnode-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **NavigationNodeCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Add([NavigationNodeCreationInformation](#navigationnodecreationinformation-class) parameters)** | [NavigationNode](#navigationnode-class) |  |
## NavigationNodeCreationInformation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AsLastNode** | bool |  |
| **ExpectedParentContainerId** | int |  |
| **IsExternal** | bool |  |
| **PreviousNode** | [NavigationNode](#navigationnode-class) |  |
| **Title** | string |  |
| **Url** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## NavigationNodeObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Children** | string |  |
| **TitleResource** | string |  |
## NavigationNodePropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AudienceIds** | string |  |
| **CurrentLCID** | string |  |
| **Id** | string |  |
| **IsDocLib** | string |  |
| **IsExternal** | string |  |
| **IsVisible** | string |  |
| **ListTemplateType** | string |  |
| **Title** | string |  |
| **Url** | string |  |
## NavigationObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **QuickLaunch** | string |  |
| **TopNavigationBar** | string |  |
## NavigationPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **UseShared** | string |  |
## NewsCollection Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **HubNews(ClientRuntimeContext context, Guid departmentId, int start, int count, bool filterByAudience, string languageOverride)** | ClientResult<[ItemsList](#itemslist-class)> |  |
| **MultiHubNews(ClientRuntimeContext context, string multiHubJson, int start, int count, bool filterByAudience, string languageOverride)** | ClientResult<[ItemsList](#itemslist-class)> |  |
| **MultiSiteNews(ClientRuntimeContext context, string multiSiteJson, int start, int count, bool filterByAudience, string languageOverride)** | ClientResult<[ItemsList](#itemslist-class)> |  |
## NewsNotificationList Class

Namespace: Microsoft.SharePoint.Client



## NgspAISettings Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **NgspAISettings(ClientRuntimeContext context)** |  |
| **NgspAISettings(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetSitesAISettings([SiteAISettingsRequest](#siteaisettingsrequest-class)[] requests)** | IEnumerable<[SiteAISettings](#siteaisettings-class)> |  |
| **GetSitesAISettingsXgeo(ClientRuntimeContext context, [SiteAISettingsRequest](#siteaisettingsrequest-class)[] requests)** | IEnumerable<[SiteAISettings](#siteaisettings-class)> |  |
## NgspDataCollection Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetNgspData(ClientRuntimeContext context, [NgspRequestParams](#ngsprequestparams-class) request)** | ClientResult<string> |  |
## NgspRequestParams Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FavoritedItems** | [FavoritedItemsParams](#favoriteditemsparams-class) |  |
| **FollowedSites** | [FollowedSitesParams](#followedsitesparams-class) |  |
| **OwnedByMe** | [OwnedByMeParams](#ownedbymeparams-class) |  |
| **RecentFiles** | [RecentFilesParams](#recentfilesparams-class) |  |
| **RecentSites** | [RecentSitesParams](#recentsitesparams-class) |  |
| **SuggestedSites** | [SuggestedSitesParams](#suggestedsitesparams-class) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## Nucleus Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **CreateEndpointList(ClientRuntimeContext context)** | void |  |
## ObjectSharingInformation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AnonymousEditLink** | string |  |
| **AnonymousViewLink** | string |  |
| **CanBeShared** | bool |  |
| **CanBeUnshared** | bool |  |
| **CanManagePermissions** | bool |  |
| **HasPendingAccessRequests** | bool |  |
| **HasPermissionLevels** | bool |  |
| **IsFolder** | bool |  |
| **IsSharedWithCurrentUser** | bool |  |
| **IsSharedWithGuest** | bool |  |
| **IsSharedWithMany** | bool |  |
| **IsSharedWithSecurityGroup** | bool |  |
| **PendingAccessRequestsLink** | string |  |
| **SharedWithUsersCollection** | [ObjectSharingInformationUserCollection](#objectsharinginformationusercollection-class) |  |
| **SharingLinks** | IEnumerable<[SharingLinkInfo](#sharinglinkinfo-class)> |  |
| **TotalFileCount** | ulong |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ObjectSharingInformation(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **CanCurrentUserShare(ClientRuntimeContext context, string docId)** | ClientResult<[UserSharingCapabilities](#usersharingcapabilities-enum)> |  |
| **CanCurrentUserShareRemote(ClientRuntimeContext context, string docId)** | ClientResult<[UserSharingCapabilities](#usersharingcapabilities-enum)> |  |
| **GetListItemSharingInformation(ClientRuntimeContext context, Guid listID, int itemID, bool excludeCurrentUser, bool excludeSiteAdmin, bool excludeSecurityGroups, bool retrieveAnonymousLinks, bool retrieveUserInfoDetails, bool checkForAccessRequests)** | [ObjectSharingInformation](#objectsharinginformation-class) |  |
| **GetObjectSharingInformation(ClientRuntimeContext context, [SecurableObject](#securableobject-class) securableObject, bool excludeCurrentUser, bool excludeSiteAdmin, bool excludeSecurityGroups, bool retrieveAnonymousLinks, bool retrieveUserInfoDetails, bool checkForAccessRequests, bool retrievePermissionLevels)** | [ObjectSharingInformation](#objectsharinginformation-class) |  |
| **GetObjectSharingInformation2(ClientRuntimeContext context, [SecurableObject](#securableobject-class) securableObject, bool excludeCurrentUser, bool excludeSiteAdmin, bool excludeSecurityGroups, bool retrieveAnonymousLinks, bool retrieveUserInfoDetails, bool checkForAccessRequests, bool retrievePermissionLevels, bool forceRetrievePermissionLevels)** | [ObjectSharingInformation](#objectsharinginformation-class) |  |
| **GetObjectSharingInformationByUrl(ClientRuntimeContext context, string objectUrl, bool excludeCurrentUser, bool excludeSiteAdmin, bool excludeSecurityGroups, bool retrieveAnonymousLinks, bool retrieveUserInfoDetails, bool checkForAccessRequests, bool retrievePermissionLevels)** | [ObjectSharingInformation](#objectsharinginformation-class) |  |
| **GetSharedWithUsers()** | ClientObjectList<[ObjectSharingInformationUser](#objectsharinginformationuser-class)> |  |
| **GetWebSharingInformation(ClientRuntimeContext context, bool excludeCurrentUser, bool excludeSiteAdmin, bool excludeSecurityGroups, bool retrieveAnonymousLinks, bool retrieveUserInfoDetails, bool checkForAccessRequests)** | [ObjectSharingInformation](#objectsharinginformation-class) |  |
## ObjectSharingInformationObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **SharedWithUsersCollection** | string |  |
## ObjectSharingInformationPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AnonymousEditLink** | string |  |
| **AnonymousViewLink** | string |  |
| **CanBeShared** | string |  |
| **CanBeUnshared** | string |  |
| **CanManagePermissions** | string |  |
| **HasPendingAccessRequests** | string |  |
| **HasPermissionLevels** | string |  |
| **IsFolder** | string |  |
| **IsSharedWithCurrentUser** | string |  |
| **IsSharedWithGuest** | string |  |
| **IsSharedWithMany** | string |  |
| **IsSharedWithSecurityGroup** | string |  |
| **PendingAccessRequestsLink** | string |  |
| **SharingLinks** | string |  |
| **TotalFileCount** | string |  |
## ObjectSharingInformationUser Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CustomRoleNames** | string |  |
| **Department** | string |  |
| **Email** | string |  |
| **HasEditPermission** | bool |  |
| **HasReviewPermission** | bool |  |
| **HasViewPermission** | bool |  |
| **Id** | int |  |
| **IsDomainGroup** | bool |  |
| **IsExternalUser** | bool |  |
| **IsMemberOfGroup** | bool |  |
| **IsSiteAdmin** | bool |  |
| **JobTitle** | string |  |
| **LoginName** | string |  |
| **Name** | string |  |
| **Picture** | string |  |
| **Principal** | [Principal](#principal-class) |  |
| **SipAddress** | string |  |
| **User** | [User](#user-class) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ObjectSharingInformationUser(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ObjectSharingInformationUserCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[ObjectSharingInformationUser](#objectsharinginformationuser-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [ObjectSharingInformationUser](#objectsharinginformationuser-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ObjectSharingInformationUserCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ObjectSharingInformationUserObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Principal** | string |  |
| **User** | string |  |
## ObjectSharingInformationUserPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **CustomRoleNames** | string |  |
| **Department** | string |  |
| **Email** | string |  |
| **HasEditPermission** | string |  |
| **HasReviewPermission** | string |  |
| **HasViewPermission** | string |  |
| **Id** | string |  |
| **IsDomainGroup** | string |  |
| **IsExternalUser** | string |  |
| **IsMemberOfGroup** | string |  |
| **IsSiteAdmin** | string |  |
| **JobTitle** | string |  |
| **LoginName** | string |  |
| **Name** | string |  |
| **Picture** | string |  |
| **SipAddress** | string |  |
## ObjectSharingSettings Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AccessRequestMode** | bool |  |
| **BlockPeoplePickerAndSharing** | bool |  |
| **CanCurrentUserManageOrganizationReadonlyLink** | bool |  |
| **CanCurrentUserManageOrganizationReadWriteLink** | bool |  |
| **CanCurrentUserManageReadonlyLink** | bool |  |
| **CanCurrentUserManageReadWriteLink** | bool |  |
| **CanCurrentUserRetrieveOrganizationReadonlyLink** | bool |  |
| **CanCurrentUserRetrieveOrganizationReadWriteLink** | bool |  |
| **CanCurrentUserRetrieveReadonlyLink** | bool |  |
| **CanCurrentUserRetrieveReadWriteLink** | bool |  |
| **CanCurrentUserShareExternally** | bool |  |
| **CanCurrentUserShareInternally** | bool |  |
| **CanCurrentUserShareToExistingGuests** | bool |  |
| **CanSendEmail** | bool |  |
| **CanSendLink** | bool |  |
| **CanShareFolder** | bool |  |
| **DefaultShareLinkPermission** | [Role](#role-enum) |  |
| **DefaultShareLinkType** | [SharingLinkKind](#sharinglinkkind-enum) |  |
| **EnforceIBSegmentFiltering** | bool |  |
| **EnforceSPOSearch** | bool |  |
| **GroupsList** | IDictionary<string, string> |  |
| **HasEditRole** | bool |  |
| **HasReadRole** | bool |  |
| **InheritingWebLink** | string |  |
| **IsGuestUser** | bool |  |
| **IsPictureLibrary** | bool |  |
| **IsUserSiteAdmin** | bool |  |
| **ItemId** | string |  |
| **ItemName** | string |  |
| **ItemUrl** | string |  |
| **ListId** | Guid |  |
| **ObjectSharingInformation** | [ObjectSharingInformation](#objectsharinginformation-class) |  |
| **PermissionsOnlyMode** | bool |  |
| **RequiredAnonymousLinkExpirationInDays** | int |  |
| **Roles** | IDictionary<string, string> |  |
| **ShareByEmailEnabled** | bool |  |
| **SharePointSettings** | [SharePointSharingSettings](#sharepointsharingsettings-class) |  |
| **SharingPermissions** | [SharingPermissionInformationCollection](#sharingpermissioninformationcollection-class) |  |
| **ShowExternalSharingWarning** | bool |  |
| **SimplifiedRoles** | IDictionary<string, string> |  |
| **SiteIBMode** | string |  |
| **SiteIBSegmentIDs** | string[] |  |
| **SupportsAclPropagation** | bool |  |
| **WebUrl** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ObjectSharingSettings(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ObjectSharingSettingsObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **ObjectSharingInformation** | string |  |
| **SharePointSettings** | string |  |
| **SharingPermissions** | string |  |
## ObjectSharingSettingsPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AccessRequestMode** | string |  |
| **BlockPeoplePickerAndSharing** | string |  |
| **CanCurrentUserManageOrganizationReadonlyLink** | string |  |
| **CanCurrentUserManageOrganizationReadWriteLink** | string |  |
| **CanCurrentUserManageReadonlyLink** | string |  |
| **CanCurrentUserManageReadWriteLink** | string |  |
| **CanCurrentUserRetrieveOrganizationReadonlyLink** | string |  |
| **CanCurrentUserRetrieveOrganizationReadWriteLink** | string |  |
| **CanCurrentUserRetrieveReadonlyLink** | string |  |
| **CanCurrentUserRetrieveReadWriteLink** | string |  |
| **CanCurrentUserShareExternally** | string |  |
| **CanCurrentUserShareInternally** | string |  |
| **CanCurrentUserShareToExistingGuests** | string |  |
| **CanSendEmail** | string |  |
| **CanSendLink** | string |  |
| **CanShareFolder** | string |  |
| **DefaultShareLinkPermission** | string |  |
| **DefaultShareLinkType** | string |  |
| **EnforceIBSegmentFiltering** | string |  |
| **EnforceSPOSearch** | string |  |
| **GroupsList** | string |  |
| **HasEditRole** | string |  |
| **HasReadRole** | string |  |
| **InheritingWebLink** | string |  |
| **IsGuestUser** | string |  |
| **IsPictureLibrary** | string |  |
| **IsUserSiteAdmin** | string |  |
| **ItemId** | string |  |
| **ItemName** | string |  |
| **ItemUrl** | string |  |
| **ListId** | string |  |
| **PermissionsOnlyMode** | string |  |
| **RequiredAnonymousLinkExpirationInDays** | string |  |
| **Roles** | string |  |
| **ShareByEmailEnabled** | string |  |
| **ShowExternalSharingWarning** | string |  |
| **SimplifiedRoles** | string |  |
| **SiteIBMode** | string |  |
| **SiteIBSegmentIDs** | string |  |
| **SupportsAclPropagation** | string |  |
| **WebUrl** | string |  |
## OneDriveItemCollection Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetSmartCacheData(ClientRuntimeContext context, IList<string> names)** | ClientArrayResult<string> |  |
## OpenWebOptions Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **InitNavigationCache** |  |
| **InitExtendedWebProperties** |  |
## OpenWebParameters Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **OpenWebParameters(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## OrganizationNews Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **OrganizationNews(ClientRuntimeContext context)** |  |
| **OrganizationNews(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetSiteReference(ClientRuntimeContext context, string orgNewsSiteUrl, bool validate)** | ClientResult<[OrganizationNewsSiteReference](#organizationnewssitereference-class)> |  |
## OrganizationNewsSiteReference Class

Namespace: Microsoft.SharePoint.Client

Base class: [PortalAndOrgNewsSiteReference](#portalandorgnewssitereference-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **TypeId** | string |  |
| **IsInDraftMode** | bool |  |
| **IsVivaBackend** | bool |  |
| **IsVivaHomeOptedOut** | bool |  |
| **SiteId** | Guid |  |
| **WebId** | Guid |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## OutputFileFormat Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Docx** |  |
| **Pdf** |  |
## OverlayColorType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **White** |  |
| **Black** |  |
| **LightGradient** |  |
| **DarkGradient** |  |
| **Unknown** |  |
## OverlayGradientDirection Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **TopToBottom** |  |
| **BottomToTop** |  |
| **LeftToRight** |  |
| **RightToLeft** |  |
## OwnedByMeParams Class

Namespace: Microsoft.SharePoint.Client

Base class: [BaseRequestParams](#baserequestparams-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **TypeId** | string |  |
| **Top** | int |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## PageType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **DefaultView** |  |
| **NormalView** |  |
| **DialogView** |  |
| **View** |  |
| **DisplayForm** |  |
| **DisplayFormDialog** |  |
| **EditForm** |  |
| **EditFormDialog** |  |
| **NewForm** |  |
| **NewFormDialog** |  |
| **SolutionForm** |  |
| **PAGE_MAXITEMS** |  |
| **Invalid** |  |
## PeopleCollection Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetCollaborators(ClientRuntimeContext context, uint top)** | ClientResult<string> |  |
| **GetCollaboratorsAsStream(ClientRuntimeContext context, uint top)** | ClientResult<Stream> |  |
## PermissionKind Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **EmptyMask** |  |
| **ViewListItems** |  |
| **AddListItems** |  |
| **EditListItems** |  |
| **DeleteListItems** |  |
| **ApproveItems** |  |
| **OpenItems** |  |
| **ViewVersions** |  |
| **DeleteVersions** |  |
| **CancelCheckout** |  |
| **ManagePersonalViews** |  |
| **ManageLists** |  |
| **ViewFormPages** |  |
| **AnonymousSearchAccessList** |  |
| **Open** |  |
| **ViewPages** |  |
| **AddAndCustomizePages** |  |
| **ApplyThemeAndBorder** |  |
| **ApplyStyleSheets** |  |
| **ViewUsageData** |  |
| **CreateSSCSite** |  |
| **ManageSubwebs** |  |
| **CreateGroups** |  |
| **ManagePermissions** |  |
| **BrowseDirectories** |  |
| **BrowseUserInfo** |  |
| **AddDelPrivateWebParts** |  |
| **UpdatePersonalWebParts** |  |
| **ManageWeb** |  |
| **AnonymousSearchAccessWebLists** |  |
| **UseClientIntegration** |  |
| **UseRemoteAPIs** |  |
| **ManageAlerts** |  |
| **CreateAlerts** |  |
| **EditMyUserInfo** |  |
| **EnumeratePermissions** |  |
| **FullMask** |  |
## PersonalListsProxy Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetPersonalListsProxy(ClientRuntimeContext context, int sortBy, string templateTypeId)** | ClientResult<Stream> |  |
## PickerSettings Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AllowEmailAddresses** | bool |  |
| **AllowOnlyEmailAddresses** | bool |  |
| **PrincipalAccountType** | string |  |
| **PrincipalSource** | [PrincipalSource](#principalsource-enum) |  |
| **QuerySettings** | [PeoplePickerQuerySettings](#peoplepickerquerysettings-class) |  |
| **UseSubstrateSearch** | bool |  |
| **VisibleSuggestions** | int |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **PickerSettings(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## PickerSettingsPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AllowEmailAddresses** | string |  |
| **AllowOnlyEmailAddresses** | string |  |
| **PrincipalAccountType** | string |  |
| **PrincipalSource** | string |  |
| **QuerySettings** | string |  |
| **UseSubstrateSearch** | string |  |
| **VisibleSuggestions** | string |  |
## PinnedItems Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **AddItem(ClientRuntimeContext context, [FavoriteListHomeItem](#favoritelisthomeitem-class) pinnedItem)** | ClientResult<[FavoriteListHomeItem](#favoritelisthomeitem-class)> |  |
| **GetItemsBy(ClientRuntimeContext context, string siteId, string listId)** | ClientResult<[FavoriteListHomeItem](#favoritelisthomeitem-class)[]> |  |
| **RemoveItem(ClientRuntimeContext context, string siteId, string listId, string webId)** | ClientResult<[FavoriteListHomeItem](#favoritelisthomeitem-class)> |  |
| **ReorderList(ClientRuntimeContext context, [FavoriteListHomeItem](#favoritelisthomeitem-class) itemToReorder, [FavoriteListHomeItem](#favoritelisthomeitem-class) itemBefore, [FavoriteListHomeItem](#favoritelisthomeitem-class) itemAfter)** | void |  |
| **UpdateItem(ClientRuntimeContext context, [FavoriteListHomeItem](#favoritelisthomeitem-class) pinnedItem)** | ClientResult<[FavoriteListHomeItem](#favoritelisthomeitem-class)> |  |
## PivotItem Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Audiences** | string[] |  |
| **Name** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## Placeholder Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DataType** | string |  |
| **EndPosition** | int |  |
| **Id** | string |  |
| **Name** | string |  |
| **ParagraphId** | string |  |
| **QuestionTitle** | string |  |
| **Source** | string |  |
| **StartPosition** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## PlaceholderV2 Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AdditionalFieldsData** | string |  |
| **ColumnId** | string |  |
| **ColumnInternalName** | string |  |
| **DataType** | string |  |
| **FieldLibraryMappedId** | string |  |
| **FieldLibraryMappedVersion** | string |  |
| **Id** | string |  |
| **IsColumnMappingActive** | bool |  |
| **IsMandatory** | bool |  |
| **Name** | string |  |
| **QuestionTitle** | string |  |
| **Source** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## PolicyTipUserAction Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Override** |  |
| **ReportFalsePositive** |  |
## PolicyTipUserActionResult Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **FalsePositiveReported** |  |
| **Overridden** |  |
| **FalsePositiveReportedAndOverridden** |  |
## PortalAndOrgNewsSiteReference Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **IsInDraftMode** | bool |  |
| **IsVivaBackend** | bool |  |
| **IsVivaHomeOptedOut** | bool |  |
| **SiteId** | Guid |  |
| **WebId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## PowerPlatformEnvironment Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **IsProvisioned** | bool |  |
| **Name** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## PowerPlatformEnvironments Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetEnvironmentId(ClientRuntimeContext context, string context_, bool forReadOnly, bool preferPersonal)** | ClientResult<[PowerPlatformEnvironment](#powerplatformenvironment-class)> |  |
## Principal Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Id** | int |  |
| **IsHiddenInUI** | bool |  |
| **LoginName** | string |  |
| **Title** | string |  |
| **PrincipalType** | [PrincipalType](#principaltype-enum) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **Principal(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## PrincipalPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Id** | string |  |
| **IsHiddenInUI** | string |  |
| **LoginName** | string |  |
| **Title** | string |  |
| **PrincipalType** | string |  |
## PropertyValues Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FieldValues** | Dictionary<string, Object> |  |
| **Item** | Object |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **PropertyValues(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **RefreshLoad()** | void |  |
## ProvisionedMigrationContainersInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DataContainerUri** | string |  |
| **EncryptionKey** | byte[] |  |
| **MetadataContainerUri** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ProvisionedMigrationQueueInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **JobQueueUri** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ProvisionedTemporaryAzureContainerInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **EncryptionKey** | byte[] |  |
| **Uri** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## PublishModernTemplatePayload Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DisableSearchAndApprovals** | bool |  |
| **DocumentLocation** | [DocumentLocation](#documentlocation-class) |  |
| **IsAssociatedWithDocForms** | bool |  |
| **Placeholders** | IEnumerable<[PlaceholderV2](#placeholderv2-class)> |  |
| **ProcessConditionalFields** | bool |  |
| **Snippets** | IEnumerable<[Snippet](#snippet-class)> |  |
| **Url** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## PublishSnippetPayload Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Placeholders** | IEnumerable<[PlaceholderV2](#placeholderv2-class)> |  |
| **Url** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## PublishTemplateV2Payload Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DestinationListContentTypeId** | string |  |
| **DestinationSiteContentTypeId** | string |  |
| **Placeholders** | IEnumerable<[PlaceholderV2](#placeholderv2-class)> |  |
| **Snippets** | IEnumerable<[Snippet](#snippet-class)> |  |
| **Url** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## PushNotificationSubscriber Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CustomArgs** | string |  |
| **DeviceAppInstanceId** | Guid |  |
| **LastModifiedTimeStamp** | DateTime |  |
| **RegistrationTimeStamp** | DateTime |  |
| **ServiceToken** | string |  |
| **SubscriberType** | string |  |
| **User** | [User](#user-class) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **PushNotificationSubscriber(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Update()** | void |  |
## PushNotificationSubscriberCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[PushNotificationSubscriber](#pushnotificationsubscriber-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [PushNotificationSubscriber](#pushnotificationsubscriber-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **PushNotificationSubscriberCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetByStoreId(string id)** | [PushNotificationSubscriber](#pushnotificationsubscriber-class) |  |
## PushNotificationSubscriberObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **User** | string |  |
## PushNotificationSubscriberPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **CustomArgs** | string |  |
| **DeviceAppInstanceId** | string |  |
| **LastModifiedTimeStamp** | string |  |
| **RegistrationTimeStamp** | string |  |
| **ServiceToken** | string |  |
| **SubscriberType** | string |  |
## QuickAccessItemCollection Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetQuickAccessItems(ClientRuntimeContext context)** | ClientResult<string> |  |
| **GetSubstrateQuickAccessItems(ClientRuntimeContext context, int top)** | ClientResult<string> |  |
## QuickLaunchOptions Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Off** |  |
| **On** |  |
| **DefaultValue** |  |
## RecentFileCollection Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **DeltaSync(ClientRuntimeContext context, int top, string startDateTime, string skipToken)** | ClientResult<string> |  |
| **GetRecommendations(ClientRuntimeContext context, int top)** | ClientResult<string> |  |
## RecentFilesParams Class

Namespace: Microsoft.SharePoint.Client

Base class: [BaseRequestParams](#baserequestparams-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **TypeId** | string |  |
| **Top** | int |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RecentList Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **color** | string |  |
| **createdByName** | string |  |
| **createdByUpn** | string |  |
| **createdDate** | string |  |
| **icon** | string |  |
| **lastModifiedDate** | string |  |
| **lastViewDate** | int |  |
| **lastviewDateTime** | string |  |
| **listId** | string |  |
| **listTitle** | string |  |
| **listUrl** | string |  |
| **listViewCounts** | IEnumerable<[CountByDate](#countbydate-class)> |  |
| **shouldRemove** | bool |  |
| **siteColor** | string |  |
| **siteId** | string |  |
| **siteTitle** | string |  |
| **siteUrl** | string |  |
| **templateTypeId** | string |  |
| **webId** | string |  |
| **webTemplateConfiguration** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **RecentList(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## RecentListCollection Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetRecentLists(ClientRuntimeContext context, int sortBy, string templateTypeId)** | ClientObjectList<[RecentList](#recentlist-class)> |  |
| **GetRecentListsWithPageContextInfo(ClientRuntimeContext context, int sortBy, string templateTypeId)** | ClientResult<Stream> |  |
| **UpdateRecentLists(ClientRuntimeContext context, string recentListsJson)** | void |  |
| **UpdateRecentListsRemote(ClientRuntimeContext context, string recentListsJson)** | void |  |
## RecentListPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **color** | string |  |
| **createdByName** | string |  |
| **createdByUpn** | string |  |
| **createdDate** | string |  |
| **icon** | string |  |
| **lastModifiedDate** | string |  |
| **lastViewDate** | string |  |
| **lastviewDateTime** | string |  |
| **listId** | string |  |
| **listTitle** | string |  |
| **listUrl** | string |  |
| **listViewCounts** | string |  |
| **shouldRemove** | string |  |
| **siteColor** | string |  |
| **siteId** | string |  |
| **siteTitle** | string |  |
| **siteUrl** | string |  |
| **templateTypeId** | string |  |
| **webId** | string |  |
| **webTemplateConfiguration** | string |  |
## RecentListProxy Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetRecentListsProxy(ClientRuntimeContext context, int sortBy, string templateTypeId)** | ClientResult<Stream> |  |
## RecentSitesParams Class

Namespace: Microsoft.SharePoint.Client

Base class: [BaseRequestParams](#baserequestparams-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **TypeId** | string |  |
| **Top** | int |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RecipientLimitsInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AliasOnly** | int |  |
| **EmailOnly** | int |  |
| **MixedRecipients** | int |  |
| **ObjectIdOnly** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RecommendationCollection Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **Dismissed(ClientRuntimeContext context, string recommendationId)** | ClientResult<string> |  |
| **Events(ClientRuntimeContext context, string eventDetails)** | ClientResult<string> |  |
| **GetRecommendationsAsStream(ClientRuntimeContext context, int top)** | ClientResult<Stream> |  |
## RecycleBinItem Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ArchivedFileSize** | long |  |
| **Author** | [User](#user-class) |  |
| **AuthorEmail** | string |  |
| **AuthorName** | string |  |
| **DeletedBy** | [User](#user-class) |  |
| **DeletedByEmail** | string |  |
| **DeletedByName** | string |  |
| **DeletedDate** | DateTime |  |
| **DeletedDateLocalFormatted** | string |  |
| **DirName** | string |  |
| **DirNamePath** | [ResourcePath](#resourcepath-class) |  |
| **UniqueId** | Guid |  |
| **Id** | Guid |  |
| **ItemState** | [RecycleBinItemState](#recyclebinitemstate-enum) |  |
| **ItemType** | [RecycleBinItemType](#recyclebinitemtype-enum) |  |
| **LeafName** | string |  |
| **LeafNamePath** | [ResourcePath](#resourcepath-class) |  |
| **RecycleBinListId** | Guid |  |
| **Size** | long |  |
| **Title** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **RecycleBinItem(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **DeleteObject()** | void |  |
| **MoveToSecondStage()** | void |  |
| **Restore()** | void |  |
## RecycleBinItemCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[RecycleBinItem](#recyclebinitem-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **PagingInfo** | string |  |
| **Item** | [RecycleBinItem](#recyclebinitem-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **RecycleBinItemCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **DeleteAll()** | void |  |
| **DeleteAllSecondStageItems()** | void |  |
| **GetById(Guid id)** | [RecycleBinItem](#recyclebinitem-class) |  |
| **MoveAllToSecondStage()** | void |  |
| **RestoreAll()** | void |  |
## RecycleBinItemCollectionPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **PagingInfo** | string |  |
## RecycleBinItemObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Author** | string |  |
| **DeletedBy** | string |  |
## RecycleBinItemPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **ArchivedFileSize** | string |  |
| **AuthorEmail** | string |  |
| **AuthorName** | string |  |
| **DeletedByEmail** | string |  |
| **DeletedByName** | string |  |
| **DeletedDate** | string |  |
| **DeletedDateLocalFormatted** | string |  |
| **DirName** | string |  |
| **DirNamePath** | string |  |
| **UniqueId** | string |  |
| **Id** | string |  |
| **ItemState** | string |  |
| **ItemType** | string |  |
| **LeafName** | string |  |
| **LeafNamePath** | string |  |
| **RecycleBinListId** | string |  |
| **Size** | string |  |
| **Title** | string |  |
## RecycleBinItemState Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **FirstStageRecycleBin** |  |
| **SecondStageRecycleBin** |  |
## RecycleBinItemType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **File** |  |
| **FileVersion** |  |
| **ListItem** |  |
| **List** |  |
| **Folder** |  |
| **FolderWithLists** |  |
| **Attachment** |  |
| **ListItemVersion** |  |
| **CascadeParent** |  |
| **Web** |  |
| **App** |  |
## RecycleBinOrderBy Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Min** |  |
| **DefaultOrderBy** |  |
| **Title** |  |
| **DirName** |  |
| **Author** |  |
| **DeletedDate** |  |
| **Size** |  |
| **DeletedBy** |  |
| **None** |  |
| **Max** |  |
## RecycleBinQueryInformation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **IsAscending** | bool |  |
| **ItemState** | [RecycleBinItemState](#recyclebinitemstate-enum) |  |
| **OrderBy** | [RecycleBinOrderBy](#recyclebinorderby-enum) |  |
| **PagingInfo** | string |  |
| **RowLimit** | int |  |
| **ShowOnlyMyItems** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RegionalSettings Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AdjustHijriDays** | short |  |
| **AlternateCalendarType** | short |  |
| **AM** | string |  |
| **CalendarType** | short |  |
| **Collation** | short |  |
| **CollationLCID** | uint |  |
| **DateFormat** | uint |  |
| **DateSeparator** | string |  |
| **DecimalSeparator** | string |  |
| **DigitGrouping** | string |  |
| **FirstDayOfWeek** | uint |  |
| **FirstWeekOfYear** | short |  |
| **InstalledLanguages** | [LanguageCollection](#languagecollection-class) |  |
| **IsEastAsia** | bool |  |
| **IsRightToLeft** | bool |  |
| **IsUIRightToLeft** | bool |  |
| **ListSeparator** | string |  |
| **LocaleId** | uint |  |
| **NegativeSign** | string |  |
| **NegNumberMode** | uint |  |
| **PM** | string |  |
| **PositiveSign** | string |  |
| **ShowWeeks** | bool |  |
| **ThousandSeparator** | string |  |
| **Time24** | bool |  |
| **TimeMarkerPosition** | uint |  |
| **TimeSeparator** | string |  |
| **TimeZone** | [TimeZone](#timezone-class) |  |
| **TimeZones** | [TimeZoneCollection](#timezonecollection-class) |  |
| **WorkDayEndHour** | short |  |
| **WorkDays** | short |  |
| **WorkDayStartHour** | short |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **RegionalSettings(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Update()** | void |  |
## RegionalSettingsObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **InstalledLanguages** | string |  |
| **TimeZone** | string |  |
| **TimeZones** | string |  |
## RegionalSettingsPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AdjustHijriDays** | string |  |
| **AlternateCalendarType** | string |  |
| **AM** | string |  |
| **CalendarType** | string |  |
| **Collation** | string |  |
| **CollationLCID** | string |  |
| **DateFormat** | string |  |
| **DateSeparator** | string |  |
| **DecimalSeparator** | string |  |
| **DigitGrouping** | string |  |
| **FirstDayOfWeek** | string |  |
| **FirstWeekOfYear** | string |  |
| **IsEastAsia** | string |  |
| **IsRightToLeft** | string |  |
| **IsUIRightToLeft** | string |  |
| **ListSeparator** | string |  |
| **LocaleId** | string |  |
| **NegativeSign** | string |  |
| **NegNumberMode** | string |  |
| **PM** | string |  |
| **PositiveSign** | string |  |
| **ShowWeeks** | string |  |
| **ThousandSeparator** | string |  |
| **Time24** | string |  |
| **TimeMarkerPosition** | string |  |
| **TimeSeparator** | string |  |
| **WorkDayEndHour** | string |  |
| **WorkDays** | string |  |
| **WorkDayStartHour** | string |  |
## RelatedField Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FieldId** | Guid |  |
| **ListId** | Guid |  |
| **LookupList** | [List](#list-class) |  |
| **RelationshipDeleteBehavior** | [RelationshipDeleteBehaviorType](#relationshipdeletebehaviortype-enum) |  |
| **WebId** | Guid |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **RelatedField(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## RelatedFieldCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[RelatedField](#relatedfield-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [RelatedField](#relatedfield-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **RelatedFieldCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## RelatedFieldObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **LookupList** | string |  |
## RelatedFieldPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **FieldId** | string |  |
| **ListId** | string |  |
| **RelationshipDeleteBehavior** | string |  |
| **WebId** | string |  |
## RelatedItem Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **IconUrl** | string |  |
| **ItemId** | int |  |
| **ListId** | string |  |
| **Title** | string |  |
| **Url** | string |  |
| **WebId** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RelatedItemManager Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **RelatedItemManager(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **AddSingleLink(ClientRuntimeContext context, string SourceListName, int SourceItemID, string SourceWebUrl, string TargetListName, int TargetItemID, string TargetWebUrl, bool TryAddReverseLink)** | void |  |
| **AddSingleLinkFromUrl(ClientRuntimeContext context, string SourceItemUrl, string TargetListName, int TargetItemID, bool TryAddReverseLink)** | void |  |
| **AddSingleLinkToUrl(ClientRuntimeContext context, string SourceListName, int SourceItemID, string TargetItemUrl, bool TryAddReverseLink)** | void |  |
| **DeleteSingleLink(ClientRuntimeContext context, string SourceListName, int SourceItemID, string SourceWebUrl, string TargetListName, int TargetItemID, string TargetWebUrl, bool TryDeleteReverseLink)** | void |  |
| **GetPageOneRelatedItems(ClientRuntimeContext context, string SourceListName, int SourceItemID)** | ClientResult<[RelatedItem](#relateditem-class)[]> |  |
| **GetRelatedItems(ClientRuntimeContext context, string SourceListName, int SourceItemID)** | ClientResult<[RelatedItem](#relateditem-class)[]> |  |
## RelationshipDeleteBehaviorType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Cascade** |  |
| **Restrict** |  |
## RemoteWeb Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CanSendEmail** | bool |  |
| **ShareByEmailEnabled** | bool |  |
| **ShareByLinkEnabled** | bool |  |
| **Web** | [Web](#web-class) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **RemoteWeb(ClientRuntimeContext context, string requestUrl)** |  |
| **RemoteWeb(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetFileByServerRelativePath([ResourcePath](#resourcepath-class) serverRelatvieFilePath)** | [File](#file-class) |  |
| **GetFileByServerRelativeUrl(string serverRelativeFileUrl)** | [File](#file-class) |  |
| **GetFileByUrl(string fileUrl)** | [File](#file-class) |  |
| **GetFolderByServerRelativeUrl(string serverRelativeUrl)** | [Folder](#folder-class) |  |
| **GetGroupById(int groupId)** | [Group](#group-class) |  |
| **GetListById(Guid listGuid)** | [List](#list-class) |  |
| **GetListByServerRelativeUrl(string serverRelativeUrl)** | [List](#list-class) |  |
## RemoteWebObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Web** | string |  |
## RemoteWebPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **CanSendEmail** | string |  |
| **ShareByEmailEnabled** | string |  |
| **ShareByLinkEnabled** | string |  |
## RenderListContextMenuDataParameters Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CascDelWarnMessage** | string |  |
| **CustomAction** | string |  |
| **Field** | string |  |
| **ID** | string |  |
| **InplaceFullListSearch** | string |  |
| **InplaceSearchQuery** | string |  |
| **IsCSR** | string |  |
| **IsXslView** | string |  |
| **ItemId** | string |  |
| **ListViewPageUrl** | string |  |
| **OverrideScope** | string |  |
| **RootFolder** | string |  |
| **View** | string |  |
| **ViewCount** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RenderListDataOptions Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **ContextInfo** |  |
| **ListData** |  |
| **ListSchema** |  |
| **MenuView** |  |
| **ListContentType** |  |
| **FileSystemItemId** |  |
| **ClientFormSchema** |  |
| **QuickLaunch** |  |
| **Spotlight** |  |
| **Visualization** |  |
| **ViewMetadata** |  |
| **DisableAutoHyperlink** |  |
| **EnableMediaTAUrls** |  |
| **ParentInfo** |  |
| **PageContextInfo** |  |
| **ClientSideComponentManifest** |  |
| **ListAvailableContentTypes** |  |
| **FolderContentTypeOrder** |  |
| **GridInitInfo** |  |
| **SiteUrlAsMediaTASPItemHost** |  |
| **AddToOneDrive** |  |
| **SPFXCustomActions** |  |
| **CustomActions** |  |
| **PreAuthorizedDownloadUrl** |  |
| **DownloadUrlNoAuth** |  |
| **ForceIncludeWOPIDocumentMetadata** |  |
| **DisableSortBehavior** |  |
## RenderListDataOverrideParameters Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CascDelWarnMessage** | string |  |
| **CustomAction** | string |  |
| **DrillDown** | string |  |
| **Field** | string |  |
| **FieldInternalName** | string |  |
| **Filter** | string |  |
| **FilterData** | string |  |
| **FilterData1** | string |  |
| **FilterData10** | string |  |
| **FilterData2** | string |  |
| **FilterData3** | string |  |
| **FilterData4** | string |  |
| **FilterData5** | string |  |
| **FilterData6** | string |  |
| **FilterData7** | string |  |
| **FilterData8** | string |  |
| **FilterData9** | string |  |
| **FilterField** | string |  |
| **FilterField1** | string |  |
| **FilterField10** | string |  |
| **FilterField2** | string |  |
| **FilterField3** | string |  |
| **FilterField4** | string |  |
| **FilterField5** | string |  |
| **FilterField6** | string |  |
| **FilterField7** | string |  |
| **FilterField8** | string |  |
| **FilterField9** | string |  |
| **FilterFields** | string |  |
| **FilterFields1** | string |  |
| **FilterFields10** | string |  |
| **FilterFields2** | string |  |
| **FilterFields3** | string |  |
| **FilterFields4** | string |  |
| **FilterFields5** | string |  |
| **FilterFields6** | string |  |
| **FilterFields7** | string |  |
| **FilterFields8** | string |  |
| **FilterFields9** | string |  |
| **FilterLookupId** | string |  |
| **FilterLookupId1** | string |  |
| **FilterLookupId10** | string |  |
| **FilterLookupId2** | string |  |
| **FilterLookupId3** | string |  |
| **FilterLookupId4** | string |  |
| **FilterLookupId5** | string |  |
| **FilterLookupId6** | string |  |
| **FilterLookupId7** | string |  |
| **FilterLookupId8** | string |  |
| **FilterLookupId9** | string |  |
| **FilterOp** | string |  |
| **FilterOp1** | string |  |
| **FilterOp10** | string |  |
| **FilterOp2** | string |  |
| **FilterOp3** | string |  |
| **FilterOp4** | string |  |
| **FilterOp5** | string |  |
| **FilterOp6** | string |  |
| **FilterOp7** | string |  |
| **FilterOp8** | string |  |
| **FilterOp9** | string |  |
| **FilterValue** | string |  |
| **FilterValue1** | string |  |
| **FilterValue10** | string |  |
| **FilterValue2** | string |  |
| **FilterValue3** | string |  |
| **FilterValue4** | string |  |
| **FilterValue5** | string |  |
| **FilterValue6** | string |  |
| **FilterValue7** | string |  |
| **FilterValue8** | string |  |
| **FilterValue9** | string |  |
| **FilterValues** | string |  |
| **FilterValues1** | string |  |
| **FilterValues10** | string |  |
| **FilterValues2** | string |  |
| **FilterValues3** | string |  |
| **FilterValues4** | string |  |
| **FilterValues5** | string |  |
| **FilterValues6** | string |  |
| **FilterValues7** | string |  |
| **FilterValues8** | string |  |
| **FilterValues9** | string |  |
| **GroupString** | string |  |
| **HasOverrideSelectCommand** | string |  |
| **ID** | string |  |
| **InplaceFullListSearch** | string |  |
| **InplaceSearchQuery** | string |  |
| **IsCSR** | string |  |
| **IsGroupRender** | string |  |
| **IsXslView** | string |  |
| **ListViewPageUrl** | string |  |
| **OverrideRowLimit** | string |  |
| **OverrideScope** | string |  |
| **OverrideSelectCommand** | string |  |
| **PageFirstRow** | string |  |
| **PageLastRow** | string |  |
| **QueryParams** | IDictionary<string, string> |  |
| **RootFolder** | string |  |
| **RootFolderUniqueId** | string |  |
| **SortDir** | string |  |
| **SortDir1** | string |  |
| **SortDir10** | string |  |
| **SortDir2** | string |  |
| **SortDir3** | string |  |
| **SortDir4** | string |  |
| **SortDir5** | string |  |
| **SortDir6** | string |  |
| **SortDir7** | string |  |
| **SortDir8** | string |  |
| **SortDir9** | string |  |
| **SortField** | string |  |
| **SortField1** | string |  |
| **SortField10** | string |  |
| **SortField2** | string |  |
| **SortField3** | string |  |
| **SortField4** | string |  |
| **SortField5** | string |  |
| **SortField6** | string |  |
| **SortField7** | string |  |
| **SortField8** | string |  |
| **SortField9** | string |  |
| **SortFields** | string |  |
| **SortFieldValues** | string |  |
| **View** | string |  |
| **ViewCount** | string |  |
| **ViewId** | string |  |
| **ViewPath** | string |  |
| **WebPartId** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RenderListDataParameters Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AddAllFields** | bool |  |
| **AddAllViewFields** | bool |  |
| **AddRegionalSettings** | bool |  |
| **AddRequiredFields** | bool |  |
| **AllowMultipleValueFilterForTaxonomyFields** | bool |  |
| **AudienceTarget** | bool |  |
| **DatesInUtc** | bool |  |
| **ExpandGroups** | bool |  |
| **ExpandUserField** | bool |  |
| **FilterOutChannelFoldersInDefaultDocLib** | bool |  |
| **FirstGroupOnly** | bool |  |
| **FolderServerRelativeUrl** | string |  |
| **ImageFieldsToTryRewriteToCdnUrls** | string |  |
| **MergeDefaultView** | bool |  |
| **ModernListBoot** | bool |  |
| **OriginalDate** | bool |  |
| **OverrideViewXml** | string |  |
| **Paging** | string |  |
| **RenderOptions** | [RenderListDataOptions](#renderlistdataoptions-enum) |  |
| **RenderURLFieldInJSON** | bool |  |
| **ReplaceGroup** | bool |  |
| **RequireFolderColoringFields** | bool |  |
| **ShowStubFile** | bool |  |
| **ViewXml** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RenderListFilterDataParameters Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ExcludeFieldFilteringHtml** | bool |  |
| **FieldInternalName** | string |  |
| **OverrideScope** | string |  |
| **ProcessQStringToCAML** | string |  |
| **ViewId** | string |  |
| **ViewXml** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RenderListFormDataOptions Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **ExcludeListSchema** |  |
| **IncludeAttachments** |  |
| **IncludeListViewData** |  |
| **IncludeAppendOnlyData** |  |
| **ListSchemaGroupedByContentType** |  |
| **IncludeSiteAssetsThumbnailMetadata** |  |
## RenderListItemDataOptions Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **UtcDates** |  |
| **IncludeAllFields** |  |
## RequestContext Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **List** | [List](#list-class) |  |
| **Site** | [Site](#site-class) |  |
| **Web** | [Web](#web-class) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **RequestContext(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetCurrent(ClientRuntimeContext Context)** | [RequestContext](#requestcontext-class) |  |
| **GetRemoteContext()** | [RequestContext](#requestcontext-class) |  |
## RequestContextObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **List** | string |  |
| **Site** | string |  |
| **Web** | string |  |
## RequestResourceConstants Class

Namespace: Microsoft.SharePoint.Client



## RequestResources Class

Namespace: Microsoft.SharePoint.Client



### Properties

| Name | Type | Summary |
|---|---|---|
| **ListId** | Guid |  |
| **UserInformationList** | bool |  |
| **WebProperties** | bool |  |
| **Features** | bool |  |
| **NavigationStructure** | bool |  |
| **ViewId** | Guid |  |
## RequestType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **GET** |  |
| **POST** |  |
| **PUT** |  |
| **DELETE** |  |
## RequestUserContext Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **User** | [User](#user-class) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **RequestUserContext(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetCurrent(ClientRuntimeContext Context)** | [RequestUserContext](#requestusercontext-class) |  |
## RequestUserContextObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **User** | string |  |
## RequestVariable Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Value** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **RequestVariable(ClientRuntimeContext context)** |  |
| **RequestVariable(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Append(string value)** | void |  |
| **Set(string value)** | void |  |
## RequestVariablePropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Value** | string |  |
## ResourcePath Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DecodedUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **FromDecodedUrl(string decodedUrl)** | [ResourcePath](#resourcepath-class) |  |
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ResourceVisualization Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Acronym** | string |  |
| **Color** | string |  |
| **PreviewImageUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RestrictAccessControlUpdate Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AllowSharingOutsideRAC** | bool |  |
| **IsPolicyEnabledAtSite** | bool |  |
| **IsPolicyEnabledAtTenant** | bool |  |
| **Justification** | string |  |
| **RestrictedAccessControlGroups** | IList<string> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RestrictContentOrgWidePolicyUpdate Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **IsPolicyEnabled** | bool |  |
| **Justification** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ReviewerInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Email** | string |  |
| **Name** | string |  |
| **ReviewerId** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RoleAssignment Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Member** | [Principal](#principal-class) |  |
| **PrincipalId** | int |  |
| **RoleDefinitionBindings** | [RoleDefinitionBindingCollection](#roledefinitionbindingcollection-class) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **RoleAssignment(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **DeleteObject()** | void |  |
| **ImportRoleDefinitionBindings([RoleDefinitionBindingCollection](#roledefinitionbindingcollection-class) roleDefinitionBindings)** | void |  |
| **Update()** | void |  |
## RoleAssignmentCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[RoleAssignment](#roleassignment-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Groups** | [GroupCollection](#groupcollection-class) |  |
| **Item** | [RoleAssignment](#roleassignment-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **RoleAssignmentCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Add([Principal](#principal-class) principal, [RoleDefinitionBindingCollection](#roledefinitionbindingcollection-class) roleBindings)** | [RoleAssignment](#roleassignment-class) |  |
| **GetByPrincipal([Principal](#principal-class) principalToFind)** | [RoleAssignment](#roleassignment-class) |  |
| **GetByPrincipalId(int principalId)** | [RoleAssignment](#roleassignment-class) |  |
## RoleAssignmentCollectionObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Groups** | string |  |
## RoleAssignmentObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Member** | string |  |
| **RoleDefinitionBindings** | string |  |
## RoleAssignmentPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **PrincipalId** | string |  |
## RoleDefinition Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **BasePermissions** | [BasePermissions](#basepermissions-class) |  |
| **Description** | string |  |
| **Hidden** | bool |  |
| **Id** | int |  |
| **Name** | string |  |
| **Order** | int |  |
| **RoleTypeKind** | [RoleType](#roletype-enum) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **RoleDefinition(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **DeleteObject()** | void |  |
| **Update()** | void |  |
## RoleDefinitionBindingCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[RoleDefinition](#roledefinition-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [RoleDefinition](#roledefinition-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **RoleDefinitionBindingCollection(ClientRuntimeContext context)** |  |
| **RoleDefinitionBindingCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Add([RoleDefinition](#roledefinition-class) roleDefinition)** | void |  |
| **Remove([RoleDefinition](#roledefinition-class) roleDefinition)** | void |  |
| **RemoveAll()** | void |  |
## RoleDefinitionCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[RoleDefinition](#roledefinition-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [RoleDefinition](#roledefinition-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **RoleDefinitionCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Add([RoleDefinitionCreationInformation](#roledefinitioncreationinformation-class) parameters)** | [RoleDefinition](#roledefinition-class) |  |
| **GetById(int id)** | [RoleDefinition](#roledefinition-class) |  |
| **GetByName(string name)** | [RoleDefinition](#roledefinition-class) |  |
| **GetByType([RoleType](#roletype-enum) roleType)** | [RoleDefinition](#roledefinition-class) |  |
| **RecreateMissingDefaultRoleDefinitions()** | void |  |
## RoleDefinitionCreationInformation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **BasePermissions** | [BasePermissions](#basepermissions-class) |  |
| **Description** | string |  |
| **Name** | string |  |
| **Order** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RoleDefinitionPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **BasePermissions** | string |  |
| **Description** | string |  |
| **Hidden** | string |  |
| **Id** | string |  |
| **Name** | string |  |
| **Order** | string |  |
| **RoleTypeKind** | string |  |
## RoleType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Guest** |  |
| **Reader** |  |
| **Contributor** |  |
| **WebDesigner** |  |
| **Administrator** |  |
| **Editor** |  |
| **Reviewer** |  |
| **RestrictedReader** |  |
| **RestrictedGuest** |  |
| **System** |  |
## RuleOverrideOptions Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Allow** |  |
| **AllowWithJustification** |  |
## RulesAssignmentModel Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CategoryTermGuid** | Guid |  |
| **RuleIdList** | IEnumerable<int> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RulesAssignmentModelResponse Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CategoryTermGuid** | Guid |  |
| **Rules** | IEnumerable<[RulesDefinition](#rulesdefinition-class)> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RulesController Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **AddAgreementRules([Web](#web-class) web, IList<[RulesDefinition](#rulesdefinition-class)> rulesDefinitions)** | IList<[RulesDefinition](#rulesdefinition-class)> |  |
| **EditAgreementRules([Web](#web-class) web, IList<[RulesDefinition](#rulesdefinition-class)> rulesDefinitions)** | IList<[RulesDefinition](#rulesdefinition-class)> |  |
| **GetAgreementRules([Web](#web-class) web, IDictionary<string, string> properties)** | IList<[RulesDefinition](#rulesdefinition-class)> |  |
| **GetAgreementRulesGroupedByRuleGroup([Web](#web-class) web, IDictionary<string, string> properties)** | IList<[RulesDefinitionGroup](#rulesdefinitiongroup-class)> |  |
| **ProvisionAgreementRulesLibrary([Web](#web-class) web)** | ClientResult<string> |  |
## RulesDefinition Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ActionForInvalidRules** | string |  |
| **CategoryID** | string |  |
| **CreatedByUser** | [ReviewerInfo](#reviewerinfo-class) |  |
| **CreatedDateTime** | string |  |
| **IsActive** | bool |  |
| **IsManual** | bool |  |
| **ModifiedByUser** | [ReviewerInfo](#reviewerinfo-class) |  |
| **ModifiedDateTime** | string |  |
| **Properties** | IEnumerable<[RulesProperties](#rulesproperties-class)> |  |
| **Risk** | [RulesRisk](#rulesrisk-enum) |  |
| **RuleGroup** | string |  |
| **RuleId** | int |  |
| **RuleStatement** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RulesDefinitionGroup Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **RuleDefinitionsList** | IList<[RulesDefinition](#rulesdefinition-class)> |  |
| **RuleGroup** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RulesProperties Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **RulesKey** | string |  |
| **RulesValue** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RulesRisk Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Default** |  |
| **Low** |  |
| **Medium** |  |
| **High** |  |
## RulesValidationAction Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Invalidated** |  |
| **Validated** |  |
## RulesValidationController Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **AddAgreementRulesValidationEntries([Web](#web-class) web, IList<[RulesValidationEntryRequest](#rulesvalidationentryrequest-class)> rulesValidationEntriesRequest, IDictionary<string, string> queryParam)** | IList<[RulesValidationEntryResponse](#rulesvalidationentryresponse-class)> |  |
| **GetAgreementRulesValidationEntries([Web](#web-class) web, IDictionary<string, string> queryParam)** | IList<[RulesValidationEntryResponse](#rulesvalidationentryresponse-class)> |  |
| **ResetAgreementRulesValidationEntries([Web](#web-class) web, IDictionary<string, string> queryParam)** | ClientResult<string> |  |
## RulesValidationEntryRequest Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Action** | [RulesValidationAction](#rulesvalidationaction-enum) |  |
| **AISuggestionText** | string |  |
| **BusinessJustification** | string |  |
| **LastUpdatedDateTime** | DateTime |  |
| **ReviewerId** | int |  |
| **RuleId** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## RulesValidationEntryResponse Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Action** | [RulesValidationAction](#rulesvalidationaction-enum) |  |
| **AISuggestionText** | string |  |
| **BusinessJustification** | string |  |
| **LastUpdatedDateTime** | DateTime |  |
| **Reviewer** | [ReviewerInfo](#reviewerinfo-class) |  |
| **Rule** | [RulesDefinition](#rulesdefinition-class) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SandboxedCodeActivationCapabilities Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Check** |  |
| **Disabled** |  |
| **Enabled** |  |
## ScriptSafeDomain Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ScriptSafeDomain(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **DeleteObject()** | void |  |
## ScriptSafeDomainEntityData Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DomainName** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ScriptSafeExternalEmbedding Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **AllowedDomains** |  |
| **All** |  |
## ScriptTypeFactory Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **CreateObjectFromScriptType(string scriptType, ClientRuntimeContext context)** | IFromJson |  |
## SearchBoxInNavBarType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Inherit** |  |
| **AllPages** |  |
| **ModernOnly** |  |
| **Hidden** |  |
## SearchResultItemCollection Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **Events(ClientRuntimeContext context, string eventDetails)** | ClientResult<string> |  |
| **GetSearchResultsAsStream(ClientRuntimeContext context, int textDecorations, string scenario, string entitytypes, string payload)** | ClientResult<Stream> |  |
| **GetSearchSuggestionsAsStream(ClientRuntimeContext context, string query, string entitytypes)** | ClientResult<Stream> |  |
## SearchScopeType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **DefaultScope** |  |
| **Tenant** |  |
| **Hub** |  |
| **Site** |  |
## SecurableObject Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FirstUniqueAncestorSecurableObject** | [SecurableObject](#securableobject-class) |  |
| **HasUniqueRoleAssignments** | bool |  |
| **RoleAssignments** | [RoleAssignmentCollection](#roleassignmentcollection-class) |  |
| **ShieldAddRoleAssignmentPushdown** | bool |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **SecurableObject(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **BreakRoleInheritance(bool copyRoleAssignments, bool clearSubscopes)** | void |  |
| **ResetRoleInheritance()** | void |  |
## SecurableObjectObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **FirstUniqueAncestorSecurableObject** | string |  |
| **RoleAssignments** | string |  |
## SecurableObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **HasUniqueRoleAssignments** | string |  |
| **ShieldAddRoleAssignmentPushdown** | string |  |
## SemanticSearchEnqueueProxy Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **EnqueueItem(ClientRuntimeContext context, [SemanticSearchCrawlerEnqueueItem](#semanticsearchcrawlerenqueueitem-class) item)** | void |  |
| **EnqueueItems(ClientRuntimeContext context, [SemanticSearchCrawlerEnqueueItem](#semanticsearchcrawlerenqueueitem-class)[] items)** | ClientResult<[SemanticSearchCrawlerEnqueueItem](#semanticsearchcrawlerenqueueitem-class)[]> |  |
| **SemanticSearchProperties(ClientRuntimeContext context)** | ClientResult<Stream> |  |
## SensitivityLabelCollection Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetSensitivityLabelsAsStream(ClientRuntimeContext context, string expand, string filter)** | ClientResult<Stream> |  |
## SensitivityLabelInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DisplayName** | string |  |
| **Id** | string |  |
| **MembersCanShare** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SensitivityLabelWorkItemType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **InteractiveAutolabel** |  |
| **NonInteractiveAutolabel** |  |
## ServerSettings Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetAlternateUrls(ClientRuntimeContext context)** | ClientObjectList<[AlternateUrl](#alternateurl-class)> |  |
| **GetGlobalInstalledLanguages(ClientRuntimeContext context, int compatibilityLevel)** | ClientResult<[Language](#language-class)[]> |  |
| **IsSharePointOnline(ClientRuntimeContext context)** | ClientResult<bool> |  |
## SharedWithMeItemCollection Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetCalendarEvents(ClientRuntimeContext context)** | ClientResult<string> |  |
| **GetSharedWithMeExternalItems(ClientRuntimeContext context, int top, bool hidden)** | ClientResult<string> |  |
| **RemoveFromSharedWithMe(ClientRuntimeContext context, string spoIds, IList<string> itemIds, IList<string> workingSetIds)** | ClientResult<string> |  |
| **RemoveItemsFromSharedWithMeViewByPath(ClientRuntimeContext context, IList<[ResourcePath](#resourcepath-class)> itemPaths)** | IList<string> |  |
| **RestoreItemsFromSharedWithMeViewByPath(ClientRuntimeContext context, IList<[ResourcePath](#resourcepath-class)> itemPaths)** | IList<string> |  |
| **RestoreToSharedWithMe(ClientRuntimeContext context, string spoIds, IList<string> itemIds, IList<string> workingSetIds)** | ClientResult<string> |  |
## SharedWithUser Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Email** | string |  |
| **Name** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SharedWithUserCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObjectCollection<[SharedWithUser](#sharedwithuser-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **TypeId** | string |  |
| **ChildItemsName** | string |  |
| **Count** | int |  |
| **Item** | [SharedWithUser](#sharedwithuser-class) |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SharePointIds Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **HubSiteId** | string |  |
| **SiteId** | string |  |
| **SiteUrl** | string |  |
| **WebId** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SharePointSharingSettings Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AddToGroupModeName** | string |  |
| **GroupNameLines** | IEnumerable<string> |  |
| **GroupRoleDefinitionNamesLines** | IEnumerable<string> |  |
| **IsMobileView** | bool |  |
| **PanelGivePermissionsVisible** | bool |  |
| **PanelShowHideMoreOptionsVisible** | bool |  |
| **PanelSimplifiedRoleSelectorVisible** | bool |  |
| **PickerProperties** | [PickerSettings](#pickersettings-class) |  |
| **RequiredScriptFileLinks** | IEnumerable<string> |  |
| **RoleDefinitionNameLines** | IEnumerable<string> |  |
| **SelectedGroup** | string |  |
| **SharedWithEnabled** | bool |  |
| **SharingCssLink** | string |  |
| **TabbedDialogEnabled** | bool |  |
| **TabToShow** | int |  |
| **txtEmailSubjectText** | string |  |
| **UserDisplayUrl** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **SharePointSharingSettings(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SharePointSharingSettingsObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **PickerProperties** | string |  |
## SharePointSharingSettingsPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AddToGroupModeName** | string |  |
| **GroupNameLines** | string |  |
| **GroupRoleDefinitionNamesLines** | string |  |
| **IsMobileView** | string |  |
| **PanelGivePermissionsVisible** | string |  |
| **PanelShowHideMoreOptionsVisible** | string |  |
| **PanelSimplifiedRoleSelectorVisible** | string |  |
| **RequiredScriptFileLinks** | string |  |
| **RoleDefinitionNameLines** | string |  |
| **SelectedGroup** | string |  |
| **SharedWithEnabled** | string |  |
| **SharingCssLink** | string |  |
| **TabbedDialogEnabled** | string |  |
| **TabToShow** | string |  |
| **txtEmailSubjectText** | string |  |
| **UserDisplayUrl** | string |  |
## SharingLinkAclState Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **NoPrincipalsOnAcl** |  |
| **LinkClaimMissingOnAcl** |  |
| **GroupMissingOnAcl** |  |
| **AllPrincipalsPresentOnAcl** |  |
## SharingLinkData Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **BlocksDownload** | bool |  |
| **Description** | string |  |
| **Embeddable** | bool |  |
| **Expiration** | string |  |
| **HasExternalGuestInvitees** | bool |  |
| **IsAddressBarLink** | bool |  |
| **IsAnonymous** | bool |  |
| **IsCreateOnlyLink** | bool |  |
| **IsFormsLink** | bool |  |
| **IsMainLink** | bool |  |
| **IsManageListLink** | bool |  |
| **IsOriginatedFromSharingFlow** | bool |  |
| **IsReviewLink** | bool |  |
| **IsSharingLink** | bool |  |
| **IsWritable** | bool |  |
| **LinkKind** | [SharingLinkKind](#sharinglinkkind-enum) |  |
| **LinkScope** | [SharingScope](#sharingscope-enum) |  |
| **ObjectType** | [SharedObjectType](#sharedobjecttype-enum) |  |
| **ObjectUniqueId** | Guid |  |
| **RequiresPassword** | bool |  |
| **RestrictedShareMembership** | bool |  |
| **RestrictToExistingRelationships** | bool |  |
| **ShareId** | Guid |  |
| **TrackLinkUsers** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SharingLinkInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AllowsAnonymousAccess** | bool |  |
| **ApplicationId** | string |  |
| **BlocksDownload** | bool |  |
| **Created** | string |  |
| **Description** | string |  |
| **Embeddable** | bool |  |
| **Expiration** | string |  |
| **HasExternalGuestInvitees** | bool |  |
| **IsActive** | bool |  |
| **IsAddressBarLink** | bool |  |
| **IsCreateOnlyLink** | bool |  |
| **IsDefault** | bool |  |
| **IsEditLink** | bool |  |
| **IsEphemeral** | bool |  |
| **IsFormsLink** | bool |  |
| **IsMainLink** | bool |  |
| **IsManageListLink** | bool |  |
| **IsReviewLink** | bool |  |
| **IsUnhealthy** | bool |  |
| **LastModified** | string |  |
| **LimitUseToApplication** | bool |  |
| **LinkAclState** | [SharingLinkAclState](#sharinglinkaclstate-enum) |  |
| **LinkKind** | [SharingLinkKind](#sharinglinkkind-enum) |  |
| **MainLinkDetails** | [MainLinkDetails](#mainlinkdetails-class) |  |
| **MeetingId** | string |  |
| **MustAlwaysUseLink** | bool |  |
| **PasswordLastModified** | string |  |
| **RequiresPassword** | bool |  |
| **RestrictedShareMembership** | bool |  |
| **RestrictToExistingRelationships** | bool |  |
| **Scope** | [SharingScope](#sharingscope-enum) |  |
| **ShareId** | Guid |  |
| **ShareTokenString** | string |  |
| **SharingLinkStatus** | [SharingLinkStatus](#sharinglinkstatus-enum) |  |
| **TrackLinkUsers** | bool |  |
| **Url** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SharingLinkKind Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Uninitialized** |  |
| **Direct** |  |
| **OrganizationView** |  |
| **OrganizationEdit** |  |
| **AnonymousView** |  |
| **AnonymousEdit** |  |
| **Flexible** |  |
## SharingLinkStatus Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Uninitialized** |  |
| **Created** |  |
| **Updated** |  |
## SharingOperationStatusCode Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **CompletedSuccessfully** |  |
| **AccessRequestsQueued** |  |
| **ParentListIsNull** |  |
| **SharingBlockedByCircleOfWork** |  |
| **ConsumerRetainInheritedPermissionsRequired** |  |
| **ExternalSharingNotAllowedViaB2BGuestInviteSetting** |  |
| **SharingToBlockedDomainB2BCollaborationSettings** |  |
| **SharingBlockedByExceedingRecipientCountLimit** |  |
| **SharingBlockedByUDP** |  |
| **SharingUnsupportedOneDriveDocumentLibrary** |  |
| **SharingBlockedByItemArchiveState** |  |
| **AnonymousLinksBlockedByChannelCapabilities** |  |
| **AlbumEditLinkNotAllowed** |  |
| **FoundWrongSPShare** |  |
| **AccessDeniedUpgradeRequired** |  |
| **MainLinkAudienceDowngradeNotAllowed** |  |
| **AlbumLinkNotAllowed** |  |
| **SharingLinkKindNotAllowed** |  |
| **UpdateMainLinkNotAllowed** |  |
| **SharingUnsupportedB2BInviteAppOnly** |  |
| **ExistingExternalUserNotAllowedOrgLink** |  |
| **SharingToBlockedBySiteRACMSGraphThrottled** |  |
| **CreateSPShareFailed** |  |
| **ItemVersionConflict** |  |
| **SharingToBlockedBySiteRAC** |  |
| **SharingToBlockedUser** |  |
| **InvitationBlockedByAADB2BCollaborationSettings** |  |
| **SharingToGuestUserNotCurrentlyOnSharedChannelNotAllowed** |  |
| **LinkTypeNotAllowedViaAMSRCT** |  |
| **ExternalSharingNotAllowedViaAMSRCT** |  |
| **PartialSuccess** |  |
| **AllRecipientsFailed** |  |
| **SharingToNonOIdRecipient** |  |
| **SharingUnsupportedCspContainerSite** |  |
| **SharingBlockedBySiteLockDown** |  |
| **NavParameterIsNotBase64UrlEncoded** |  |
| **NavParameterExceedsLengthLimit** |  |
| **ObjectLocked** |  |
| **NumUsersOverlimit** |  |
| **NumInvitationsOverlimit** |  |
| **ExternalInviteeNotAllowedForFluidComponent** |  |
| **SharingWebBlockedForChannelSite** |  |
| **MembersCannotShareNonListItem** |  |
| **InvalidPermissionLevel** |  |
| **SharingToBlockedUserOnODB** |  |
| **SharingToUnresolvedEntity** |  |
| **SharingToInvalidEmail** |  |
| **SharingToBlockedDomain** |  |
| **SharingAnonymousLink** |  |
| **ClaimNotAllowed** |  |
| **InvitationNotSent** |  |
| **UpdateSPShareFailed** |  |
| **SharingBlockedByVirusCheckStatus** |  |
| **SharingBlockedBySiteIBMode** |  |
| **StubFileSharingNotAllowed** |  |
| **AnyoneLinkDisabledForFileType** |  |
| **ExternalInvitationFailedUnexpected** |  |
| **AnonymousLinkDisallowedFileType** |  |
| **WebNotShareableByLink** |  |
| **ListNotShareableByLink** |  |
| **WebNotFound** |  |
| **ListNotFound** |  |
| **AnonymousLinkBlockedBySiteIB** |  |
| **AddressBarLinkNotUpdateable** |  |
| **LimitedAccessLockdownModeEnabled** |  |
| **DuplicateValuesInSharingList** |  |
| **ExternalInvitationFailed** |  |
| **UserIsInBlockedSecurityGroupForODB** |  |
| **SecurableNotFound** |  |
| **ExternalInviteeNotAllowed** |  |
| **ShareDoesNotExist** |  |
| **UserBlockedByWhoCanShareSettings** |  |
| **AnonymousEditLinkNotAllowedByTenant** |  |
| **DocumentIsProtectedByDLP** |  |
| **AccessDeniedNotEnoughPermissions** |  |
| **AccessDeniedToAnonGuest** |  |
| **ObjectNotShareableByLink** |  |
| **RoledefinitionNotFound** |  |
| **NonClaimsWebapp** |  |
| **IRMIsEnabled** |  |
| **DocLibIsCatalog** |  |
| **ParentListIsPrivate** |  |
| **ListItemNotFound** |  |
| **NotSupportedByWOPI** |  |
| **ShareByLinkDisabled** |  |
| **ForceCheckoutEditLink** |  |
| **FileNotFound** |  |
| **RequestThrottled** |  |
| **MountPointSharingNotAllowed** |  |
| **InvalidObjectStatus** |  |
| **SharingBufferExceeded** |  |
| **OperationCancelled** |  |
| **TooManyChildItemsWithUniqueScopes** |  |
| **UserDoesNotExist** |  |
| **InvalidValue** |  |
| **QuotaExceeded** |  |
| **NestedGroupsNotSupported** |  |
| **ObjectNotSupported** |  |
| **CapabilityDisabled** |  |
| **ListUniqueScopesExceeded** |  |
| **EmailBodyTooLong** |  |
| **UnknownError** |  |
| **CrossSiteRequestNotSupported** |  |
| **AccessDenied** |  |
| **NoResolvedUsers** |  |
## SharingPermissionInformation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **IsDefaultPermission** | bool |  |
| **PermissionDescription** | string |  |
| **PermissionId** | string |  |
| **PermissionKind** | [SharingPermissionKind](#sharingpermissionkind-enum) |  |
| **PermissionName** | string |  |
| **PermissionRoleType** | [RoleType](#roletype-enum) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **SharingPermissionInformation(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SharingPermissionInformationCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[SharingPermissionInformation](#sharingpermissioninformation-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [SharingPermissionInformation](#sharingpermissioninformation-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **SharingPermissionInformationCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SharingPermissionInformationPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **IsDefaultPermission** | string |  |
| **PermissionDescription** | string |  |
| **PermissionId** | string |  |
| **PermissionKind** | string |  |
| **PermissionName** | string |  |
| **PermissionRoleType** | string |  |
## SharingPermissionKind Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Group** |  |
| **Role** |  |
## SharingResult Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ErrorMessage** | string |  |
| **GroupsSharedWith** | [GroupCollection](#groupcollection-class) |  |
| **GroupUsersAddedTo** | [Group](#group-class) |  |
| **IconUrl** | string |  |
| **InvitedUsers** | IList<[SPInvitationCreationResult](#spinvitationcreationresult-class)> |  |
| **Name** | string |  |
| **PermissionsPageRelativeUrl** | string |  |
| **StatusCode** | [SharingOperationStatusCode](#sharingoperationstatuscode-enum) |  |
| **UniquelyPermissionedUsers** | IList<[UserSharingResult](#usersharingresult-class)> |  |
| **Url** | string |  |
| **UsersAddedToGroup** | IList<[UserSharingResult](#usersharingresult-class)> |  |
| **UsersWithAccessRequests** | [SharingUserCollection](#sharingusercollection-class) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **SharingResult(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SharingResultObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **GroupsSharedWith** | string |  |
| **GroupUsersAddedTo** | string |  |
| **UsersWithAccessRequests** | string |  |
## SharingResultPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **ErrorMessage** | string |  |
| **IconUrl** | string |  |
| **InvitedUsers** | string |  |
| **Name** | string |  |
| **PermissionsPageRelativeUrl** | string |  |
| **StatusCode** | string |  |
| **UniquelyPermissionedUsers** | string |  |
| **Url** | string |  |
| **UsersAddedToGroup** | string |  |
## SharingState Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Unspecified** |  |
| **On** |  |
| **Off** |  |
## SharingUserCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[User](#user-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [User](#user-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **SharingUserCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ShowInFiltersPaneStatus Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Auto** |  |
| **Pinned** |  |
| **Removed** |  |
## Site Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AllowCreateDeclarativeWorkflow** | bool |  |
| **AllowDesigner** | bool |  |
| **AllowedExternalDomains** | [HTMLFieldSecuritySetting](#htmlfieldsecuritysetting-class) |  |
| **AllowExternalEmbeddingWrapper** | [ScriptSafeExternalEmbedding](#scriptsafeexternalembedding-enum) |  |
| **AllowMasterPageEditing** | bool |  |
| **AllowRevertFromTemplate** | bool |  |
| **AllowSaveDeclarativeWorkflowAsTemplate** | bool |  |
| **AllowSavePublishDeclarativeWorkflow** | bool |  |
| **AllowSelfServiceUpgrade** | bool |  |
| **AllowSelfServiceUpgradeEvaluation** | bool |  |
| **Audit** | [Audit](#audit-class) |  |
| **AuditLogTrimmingRetention** | int |  |
| **CanSyncHubSitePermissions** | bool |  |
| **CanUpgrade** | bool |  |
| **ChannelCapabilities** | [ChannelCapabilities](#channelcapabilities-class) |  |
| **ChannelGroupId** | Guid |  |
| **Classification** | string |  |
| **CommentsOnSitePagesDisabled** | bool |  |
| **CompatibilityLevel** | int |  |
| **ComplianceAttribute** | string |  |
| **CopilotSearchOptOut** | bool |  |
| **CurrentChangeToken** | [ChangeToken](#changetoken-class) |  |
| **CustomizedFormsPages** | [CustomizedFormsPageCollection](#customizedformspagecollection-class) |  |
| **CustomScriptSafeDomains** | [SPScriptSafeDomainsCollection](#spscriptsafedomainscollection-class) |  |
| **DisableAppViews** | bool |  |
| **DisableCompanyWideSharingLinks** | bool |  |
| **DisableFlows** | bool |  |
| **EventReceivers** | [EventReceiverDefinitionCollection](#eventreceiverdefinitioncollection-class) |  |
| **ExternalSharingTipsEnabled** | bool |  |
| **ExternalUserExpirationInDays** | int |  |
| **Features** | [FeatureCollection](#featurecollection-class) |  |
| **GeoLocation** | string |  |
| **GroupId** | Guid |  |
| **HubSiteId** | Guid |  |
| **HubSiteSynchronizableVisitorGroup** | [Group](#group-class) |  |
| **Id** | Guid |  |
| **SensitivityLabelId** | string |  |
| **SensitivityLabel** | Guid |  |
| **IsHubSite** | bool |  |
| **IsPersonalSiteOverLicenseQuota** | bool |  |
| **IsPersonalSiteStorageLimitSetOnPaygTenant** | bool |  |
| **IsRestrictContentOrgWideSearchPolicyEnforcedOnSite** | bool |  |
| **IsRestrictedAccessControlPolicyEnforcedOnSite** | bool |  |
| **IsRestrictedContentDiscoveryforCopilotAndAgentsEnabled** | bool |  |
| **IsScheduledForRemoval** | bool |  |
| **IsUnlicensedOdb** | bool |  |
| **LockIssue** | string |  |
| **MaxItemsPerThrottledOperation** | uint |  |
| **MediaTranscriptionDisabled** | bool |  |
| **NeedsB2BUpgrade** | bool |  |
| **Owner** | [User](#user-class) |  |
| **ResourcePath** | [ResourcePath](#resourcepath-class) |  |
| **PrimaryUri** | string |  |
| **ReadOnly** | bool |  |
| **RecycleBin** | [RecycleBinItemCollection](#recyclebinitemcollection-class) |  |
| **RelatedGroupId** | Guid |  |
| **RequiredDesignerVersion** | string |  |
| **RestrictContentOrgWideSearchUpdate** | [RestrictContentOrgWidePolicyUpdate](#restrictcontentorgwidepolicyupdate-class) |  |
| **RestrictedAccessControlGroupsDelegatedOnSite** | [RestrictAccessControlUpdate](#restrictaccesscontrolupdate-class) |  |
| **RestrictedAccessControlGroupsEnforcedOnSite** | IList<string> |  |
| **RootWeb** | [Web](#web-class) |  |
| **SandboxedCodeActivationCapability** | [SandboxedCodeActivationCapabilities](#sandboxedcodeactivationcapabilities-enum) |  |
| **ScheduledDateForRemoval** | string |  |
| **SearchBoxInNavBar** | [SearchBoxInNavBarType](#searchboxinnavbartype-enum) |  |
| **SearchBoxPlaceholderText** | string |  |
| **SecondaryContact** | [User](#user-class) |  |
| **SensitivityLabelInfo** | [SensitivityLabelInfo](#sensitivitylabelinfo-class) |  |
| **ServerRelativePath** | [ResourcePath](#resourcepath-class) |  |
| **ServerRelativeUrl** | string |  |
| **ShareByEmailEnabled** | bool |  |
| **ShareByLinkEnabled** | bool |  |
| **ShowPeoplePickerSuggestionsForGuestUsers** | bool |  |
| **ShowUrlStructure** | bool |  |
| **SitePolicyEnabled** | bool |  |
| **SocialBarOnSitePagesDisabled** | bool |  |
| **StatusBarLink** | string |  |
| **StatusBarText** | string |  |
| **ThicketSupportDisabled** | bool |  |
| **TrimAuditLog** | bool |  |
| **UIVersionConfigurationEnabled** | bool |  |
| **UnifiedDomainUrl** | string |  |
| **UnlicensedOdbLicenseEnforcementWarningContext** | [UnlicensedOdbLicenseEnforcementWarningContext](#unlicensedodblicenseenforcementwarningcontext-class) |  |
| **UpgradeInfo** | [UpgradeInfo](#upgradeinfo-class) |  |
| **UpgradeReminderDate** | DateTime |  |
| **UpgradeScheduled** | bool |  |
| **UpgradeScheduledDate** | DateTime |  |
| **Upgrading** | bool |  |
| **Url** | string |  |
| **Usage** | [UsageInfo](#usageinfo-class) |  |
| **UserCustomActions** | [UserCustomActionCollection](#usercustomactioncollection-class) |  |
| **VersionPolicyForNewLibrariesTemplate** | [SiteVersionPolicyManager](#siteversionpolicymanager-class) |  |
| **WriteLocked** | bool |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **Site(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **CancelDeleteFileVersions()** | void |  |
| **CancelSetVersionPolicyForDocLibs()** | void |  |
| **CreateCopyJob(string[] exportObjectUris, string destinationUri, [CopyMigrationOptions](#copymigrationoptions-class) options)** | ClientResult<[CopyMigrationInfo](#copymigrationinfo-class)> |  |
| **CreateCopyJobs(string[] exportObjectUris, string destinationUri, [CopyMigrationOptions](#copymigrationoptions-class) options)** | IList<[CopyMigrationInfo](#copymigrationinfo-class)> |  |
| **CreateMigrationIngestionJob(Guid gWebId, string azureContainerSourceUri, string azureContainerManifestUri, string azureQueueReportUri, [IngestionTaskKey](#ingestiontaskkey-class) ingestionTaskKey)** | ClientResult<Guid> |  |
| **CreateMigrationJob(Guid gWebId, string azureContainerSourceUri, string azureContainerManifestUri, string azureQueueReportUri)** | ClientResult<Guid> |  |
| **CreateMigrationJobEncrypted(Guid gWebId, string azureContainerSourceUri, string azureContainerManifestUri, string azureQueueReportUri, [EncryptionOption](#encryptionoption-class) options)** | ClientResult<Guid> |  |
| **CreatePreviewSPSite(bool upgrade, bool sendemail)** | void |  |
| **CreateSPAsyncReadJob(string url, [AsyncReadOptions](#asyncreadoptions-class) readOptions, [EncryptionOption](#encryptionoption-class) encryptionOption, string azureContainerManifestUri, string azureQueueReportUri)** | ClientResult<[AsyncReadJobInfo](#asyncreadjobinfo-class)> |  |
| **CreateSPAsyncReadJobWithMultiUrl(string[] urls, [AsyncReadOptions](#asyncreadoptions-class) readOptions, [EncryptionOption](#encryptionoption-class) encryptionOption, string azureContainerManifestUri, string azureQueueReportUri)** | ClientResult<[AsyncReadJobInfo](#asyncreadjobinfo-class)> |  |
| **DeleteMigrationJob(Guid id)** | ClientResult<bool> |  |
| **EnqueueApplySensitivityLabelWork([AutoLabellingWorkInformation](#autolabellingworkinformation-class) workItemInformation)** | ClientResult<[EnqueueJobInformation](#enqueuejobinformation-class)> |  |
| **Exists(ClientRuntimeContext context, string url)** | ClientResult<bool> |  |
| **ExtendUpgradeReminderDate()** | void |  |
| **GetBringYourOwnKeyRecoveryKeyMode()** | ClientResult<[CustomerRecoveryKeyMode](#customerrecoverykeymode-enum)> |  |
| **GetBringYourOwnKeySiteStatus()** | ClientResult<[CustomerKeyStatusInfo](#customerkeystatusinfo-class)> |  |
| **GetBringYourOwnKeyTenantStatus()** | ClientResult<[CustomerKeyStatusInfo](#customerkeystatusinfo-class)> |  |
| **GetCatalog(int typeCatalog)** | [List](#list-class) |  |
| **GetChanges([ChangeQuery](#changequery-class) query)** | [ChangeCollection](#changecollection-class) |  |
| **GetCopyJobProgress([CopyMigrationInfo](#copymigrationinfo-class) copyJobInfo)** | ClientResult<[CopyJobProgress](#copyjobprogress-class)> |  |
| **GetCustomListTemplates([Web](#web-class) web)** | [ListTemplateCollection](#listtemplatecollection-class) |  |
| **GetEbarProtectionUnitsExistByIds(ClientRuntimeContext context, Guid siteSubscriptionId, Guid[] protectionUnitIds)** | ClientResult<IDictionary<string, bool>> |  |
| **GetEbarRestoreSessionExistsById(ClientRuntimeContext context, Guid siteSubscriptionId, Guid restoreSessionId)** | ClientResult<bool> |  |
| **GetMigrationJobProgress(Guid jobId, string nextToken)** | ClientResult<[MigrationJobProgress](#migrationjobprogress-class)> |  |
| **GetMigrationJobStatus(Guid id)** | ClientResult<[MigrationJobState](#migrationjobstate-enum)> |  |
| **GetMigrationStatus()** | [SPMigrationJobStatusCollection](#spmigrationjobstatuscollection-class) |  |
| **GetProgressForDeleteFileVersions()** | ClientResult<string> |  |
| **GetProgressForExpireFileVersionsBySchedule([ResourcePath](#resourcepath-class) scheduleFilePath)** | ClientResult<string> |  |
| **GetProgressForFileVersionExpirationReport(string reportFileUrl)** | ClientResult<string> |  |
| **GetProgressForSetVersionPolicyForDocLibs()** | ClientResult<string> |  |
| **GetRecycleBinItems(string pagingInfo, int rowLimit, bool isAscending, [RecycleBinOrderBy](#recyclebinorderby-enum) orderBy, [RecycleBinItemState](#recyclebinitemstate-enum) itemState)** | [RecycleBinItemCollection](#recyclebinitemcollection-class) |  |
| **GetSitesExistBySiteIds(ClientRuntimeContext context, Guid siteSubscriptionId, Guid[] siteIds)** | ClientResult<IDictionary<string, bool>> |  |
| **GetSitesExistBySiteUrls(ClientRuntimeContext context, Guid siteSubscriptionId, string[] urls)** | ClientResult<IDictionary<string, bool>> |  |
| **GetUrlById(ClientRuntimeContext context, Guid id, bool stopRedirect)** | ClientResult<string> |  |
| **GetUrlByIdForWeb(ClientRuntimeContext context, Guid id, bool stopRedirect, Guid webId)** | ClientResult<string> |  |
| **GetWebPath(Guid siteId, Guid webId)** | ClientResult<[ResourcePath](#resourcepath-class)> |  |
| **GetWebTemplates(uint LCID, int overrideCompatLevel)** | [WebTemplateCollection](#webtemplatecollection-class) |  |
| **Invalidate()** | void |  |
| **NeedsUpgradeByType(bool versionUpgrade, bool recursive)** | ClientResult<bool> |  |
| **NeedsUpgradeByTypeFromSpoShell(bool versionUpgrade, bool recursive)** | ClientResult<bool> |  |
| **OnboardTenantForBringYourOwnKey([CustomerKeyInfo](#customerkeyinfo-class) keyInfo)** | ClientResult<[CustomerKeyStatusInfo](#customerkeystatusinfo-class)> |  |
| **OpenWeb(string strUrl)** | [Web](#web-class) |  |
| **OpenWebById(Guid gWebId)** | [Web](#web-class) |  |
| **OpenWebUsingPath([ResourcePath](#resourcepath-class) path)** | [Web](#web-class) |  |
| **ProcessStorageMetricsChanges()** | void |  |
| **ProvisionMigrationContainers()** | ClientResult<[ProvisionedMigrationContainersInfo](#provisionedmigrationcontainersinfo-class)> |  |
| **ProvisionMigrationQueue()** | ClientResult<[ProvisionedMigrationQueueInfo](#provisionedmigrationqueueinfo-class)> |  |
| **ProvisionTemporaryAzureContainer()** | ClientResult<[ProvisionedTemporaryAzureContainerInfo](#provisionedtemporaryazurecontainerinfo-class)> |  |
| **RecoverTenantForBringYourOwnKey([CustomerKeyInfo](#customerkeyinfo-class) keyInfo)** | ClientResult<[CustomerKeyStatusInfo](#customerkeystatusinfo-class)> |  |
| **RollTenantBringYourOwnKey([CustomerKeyVaultKeyType](#customerkeyvaultkeytype-enum) keyType, [CustomerKeyVaultInfo](#customerkeyvaultinfo-class) keyVaultInfo)** | ClientResult<[CustomerKeyStatusInfo](#customerkeystatusinfo-class)> |  |
| **RunHealthCheck(Guid ruleId, bool bRepair, bool bRunAlways)** | [SiteHealthSummary](#sitehealthsummary-class) |  |
| **RunUpgradeSiteSession(bool versionUpgrade, bool queueOnly, bool sendEmail)** | void |  |
| **SetIsContributorOwnerEnabledPropertyForDefaultDocLib(bool propertyValue, bool forceDocLibActivation, bool deleteIfDocLibAlreadyExists, bool allowDeleteOfContributorOwnerEnabledDocLib)** | ClientResult<bool> |  |
| **StartDeleteFileVersions(int deleteOlderThanDays)** | void |  |
| **StartDeleteFileVersionsByMode([FileVersionBatchDeleteParameters](#fileversionbatchdeleteparameters-class) batchDeleteParameters)** | void |  |
| **StartExpireFileVersionsBySchedule([ResourcePath](#resourcepath-class) scheduleFilePath)** | void |  |
| **StartFileVersionExpirationReport(string reportFileUrl)** | void |  |
| **StartSetVersionPolicyForDocLibs(bool enableAutoTrim, int majorVersionLimit, int majorWithMinorVersionsLimit, int expireAfterDays)** | void |  |
| **UpdateClientObjectModelUseRemoteAPIsPermissionSetting(bool requireUseRemoteAPIs)** | void |  |
## SiteAISettings Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ErrorMessage** | string |  |
| **IsRestrictedContentDiscoverabilityEnabled** | bool |  |
| **IsSuccess** | bool |  |
| **KnowledgeAgentEnabled** | bool |  |
| **SiteId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SiteAISettingsRequest Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **SiteId** | Guid |  |
| **SiteUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SiteObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Audit** | string |  |
| **CustomScriptSafeDomains** | string |  |
| **EventReceivers** | string |  |
| **Features** | string |  |
| **HubSiteSynchronizableVisitorGroup** | string |  |
| **Owner** | string |  |
| **RecycleBin** | string |  |
| **RootWeb** | string |  |
| **SecondaryContact** | string |  |
| **UserCustomActions** | string |  |
| **VersionPolicyForNewLibrariesTemplate** | string |  |
## SitePageCreationMode Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **CheckedOut** |  |
| **CheckedIn** |  |
| **CheckedInAndLocked** |  |
## SitePropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AllowCreateDeclarativeWorkflow** | string |  |
| **AllowDesigner** | string |  |
| **AllowedExternalDomains** | string |  |
| **AllowExternalEmbeddingWrapper** | string |  |
| **AllowMasterPageEditing** | string |  |
| **AllowRevertFromTemplate** | string |  |
| **AllowSaveDeclarativeWorkflowAsTemplate** | string |  |
| **AllowSavePublishDeclarativeWorkflow** | string |  |
| **AllowSelfServiceUpgrade** | string |  |
| **AllowSelfServiceUpgradeEvaluation** | string |  |
| **AuditLogTrimmingRetention** | string |  |
| **CanSyncHubSitePermissions** | string |  |
| **CanUpgrade** | string |  |
| **ChannelCapabilities** | string |  |
| **ChannelGroupId** | string |  |
| **Classification** | string |  |
| **CommentsOnSitePagesDisabled** | string |  |
| **CompatibilityLevel** | string |  |
| **ComplianceAttribute** | string |  |
| **CopilotSearchOptOut** | string |  |
| **CurrentChangeToken** | string |  |
| **CustomizedFormsPages** | string |  |
| **DisableAppViews** | string |  |
| **DisableCompanyWideSharingLinks** | string |  |
| **DisableFlows** | string |  |
| **ExternalSharingTipsEnabled** | string |  |
| **ExternalUserExpirationInDays** | string |  |
| **GeoLocation** | string |  |
| **GroupId** | string |  |
| **HubSiteId** | string |  |
| **Id** | string |  |
| **SensitivityLabelId** | string |  |
| **SensitivityLabel** | string |  |
| **IsHubSite** | string |  |
| **IsPersonalSiteOverLicenseQuota** | string |  |
| **IsPersonalSiteStorageLimitSetOnPaygTenant** | string |  |
| **IsRestrictContentOrgWideSearchPolicyEnforcedOnSite** | string |  |
| **IsRestrictedAccessControlPolicyEnforcedOnSite** | string |  |
| **IsRestrictedContentDiscoveryforCopilotAndAgentsEnabled** | string |  |
| **IsScheduledForRemoval** | string |  |
| **IsUnlicensedOdb** | string |  |
| **LockIssue** | string |  |
| **MaxItemsPerThrottledOperation** | string |  |
| **MediaTranscriptionDisabled** | string |  |
| **NeedsB2BUpgrade** | string |  |
| **ResourcePath** | string |  |
| **PrimaryUri** | string |  |
| **ReadOnly** | string |  |
| **RelatedGroupId** | string |  |
| **RequiredDesignerVersion** | string |  |
| **RestrictContentOrgWideSearchUpdate** | string |  |
| **RestrictedAccessControlGroupsDelegatedOnSite** | string |  |
| **RestrictedAccessControlGroupsEnforcedOnSite** | string |  |
| **SandboxedCodeActivationCapability** | string |  |
| **ScheduledDateForRemoval** | string |  |
| **SearchBoxInNavBar** | string |  |
| **SearchBoxPlaceholderText** | string |  |
| **SensitivityLabelInfo** | string |  |
| **ServerRelativePath** | string |  |
| **ServerRelativeUrl** | string |  |
| **ShareByEmailEnabled** | string |  |
| **ShareByLinkEnabled** | string |  |
| **ShowPeoplePickerSuggestionsForGuestUsers** | string |  |
| **ShowUrlStructure** | string |  |
| **SitePolicyEnabled** | string |  |
| **SocialBarOnSitePagesDisabled** | string |  |
| **StatusBarLink** | string |  |
| **StatusBarText** | string |  |
| **ThicketSupportDisabled** | string |  |
| **TrimAuditLog** | string |  |
| **UIVersionConfigurationEnabled** | string |  |
| **UnifiedDomainUrl** | string |  |
| **UnlicensedOdbLicenseEnforcementWarningContext** | string |  |
| **UpgradeInfo** | string |  |
| **UpgradeReminderDate** | string |  |
| **UpgradeScheduled** | string |  |
| **UpgradeScheduledDate** | string |  |
| **Upgrading** | string |  |
| **Url** | string |  |
| **Usage** | string |  |
| **WriteLocked** | string |  |
## SiteTemplate Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Name** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SiteThemes Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **themeData** | IList<[ThemeData](#themedata-class)> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SiteUrl Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **SiteUrl(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SiteVersionPolicyManager Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **MajorVersionLimit** | int |  |
| **VersionPolicies** | [VersionPolicyManager](#versionpolicymanager-class) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **SiteVersionPolicyManager(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **InheritTenantSettings()** | void |  |
| **SetAutoExpiration()** | void |  |
| **SetExpireAfter(int majorVersionLimit, int expireAfterDays)** | void |  |
| **SetNoExpiration(int majorVersionLimit)** | void |  |
## SiteVersionPolicyManagerObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **VersionPolicies** | string |  |
## SiteVersionPolicyManagerPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **MajorVersionLimit** | string |  |
## SmartCache Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **Update(ClientRuntimeContext context, string smartCacheJson)** | void |  |
## SmartTemplateContentType Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Id** | string |  |
| **Name** | string |  |
| **PublishStatus** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## Snippet Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Id** | string |  |
| **Name** | string |  |
| **Placeholders** | IEnumerable<[PlaceholderV2](#placeholderv2-class)> |  |
| **SnippetLibraryMappedId** | string |  |
| **SnippetLibraryMappedVersion** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPAgreementResults Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Results** | IDictionary<string, string> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPAgreementsSite Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CreatedDateTime** | DateTime |  |
| **Description** | string |  |
| **GroupId** | string |  |
| **LastModifiedDateTime** | DateTime |  |
| **ResourceVisualization** | [ResourceVisualization](#resourcevisualization-class) |  |
| **SharePointIds** | [SharePointIds](#sharepointids-class) |  |
| **Template** | [SiteTemplate](#sitetemplate-class) |  |
| **Title** | string |  |
| **WebUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPAgreementState Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Draft** |  |
| **Published** |  |
| **InReview** |  |
| **Reviewed** |  |
| **InApproval** |  |
| **Approved** |  |
| **InESign** |  |
| **ESigned** |  |
| **Executed** |  |
| **Terminated** |  |
| **Amended** |  |
| **Expired** |  |
| **ExtractionPending** |  |
| **UserConfirmationPending** |  |
| **ESignedAndFileNotCopied** |  |
| **None** |  |
## SPAIPLabelExtractionStatus Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Extracted** |  |
| **NotExtracted** |  |
| **Error** |  |
## SPChangeActivityType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **NoActivity** |  |
| **Hashtag** |  |
| **Spotlight** |  |
| **Comment** |  |
## SPClientUtility Class

Namespace: Microsoft.SharePoint.Client



### Properties

| Name | Type | Summary |
|---|---|---|
| **ODataNamespaceManager** | XmlNamespaceManager |  |
## SPDataLeakagePreventionStatusInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ContainsConfidentialInfo** | bool |  |
| **ContainsConfidentialInfoLearnMoreUrl** | string |  |
| **ExternalSharingTipsEnabled** | bool |  |
| **ExternalSharingTipsLearnMoreUrl** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **SPDataLeakagePreventionStatusInfo(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SPDataLeakagePreventionStatusInfoPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **ContainsConfidentialInfo** | string |  |
| **ContainsConfidentialInfoLearnMoreUrl** | string |  |
| **ExternalSharingTipsEnabled** | string |  |
| **ExternalSharingTipsLearnMoreUrl** | string |  |
## SpecialFolderType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Attachment** |  |
| **Photos** |  |
| **CameraRoll** |  |
| **Music** |  |
| **Apps** |  |
| **AppRoot** |  |
| **Desktop** |  |
| **Documents** |  |
| **ScreenShots** |  |
| **Templates** |  |
| **OfficeScripts** |  |
| **Recordings** |  |
| **Meetings** |  |
| **Storyline** |  |
| **Downloads** |  |
| **Videos** |  |
| **Playlists** |  |
| **Remix** |  |
| **SavedPictures** |  |
| **CameraImports** |  |
| **SamsungGallery** |  |
| **SDCard** |  |
| **SamsungCloudDrive** |  |
| **Albums** |  |
| **Public** |  |
| **Imports** |  |
| **VideoClips** |  |
| **CopilotUploads** |  |
| **Uploads** |  |
| **AudioOverviews** |  |
| **CopilotV2** |  |
| **CopilotCreatedV2** |  |
| **CopilotUploadedV2** |  |
| **Coworker** |  |
| **MicrosoftEdge** |  |
| **MicrosoftEdgeDownloads** |  |
| **Shortcuts** |  |
| **OrganizationTemplates** |  |
| **CopilotCodeV2** |  |
## SPEffectiveInformationRightsManagementSettingsSource Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **File** |  |
| **List** |  |
| **Rule** |  |
## SPFocalPoint Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FocalPointX** | double |  |
| **FocalPointY** | double |  |
| **Hash** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPHSite Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **SPHSite(ClientRuntimeContext context)** |  |
| **SPHSite(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **AddHomeSite(string siteUrl, int order, Guid[] audiences, bool vivaConnectionsDefaultStart, bool isInDraftMode)** | ClientResult<[TargetedSiteDetails](#targetedsitedetails-class)> |  |
| **AddOrgNewsSite(ClientRuntimeContext context, string siteUrl)** | ClientResult<Guid> |  |
| **AddSPHomeNavNode(ClientRuntimeContext context, Guid siteId)** | ClientResult<bool> |  |
| **AssertSiteInSubscription(ClientRuntimeContext context, string url, Guid contextSubscriptionId)** | void |  |
| **GetSiteReferenceXgeo(ClientRuntimeContext context, string siteUrl)** | ClientResult<[PortalAndOrgNewsSiteReference](#portalandorgnewssitereference-class)> |  |
| **GetSiteTitleXgeo(ClientRuntimeContext context, string siteUrl)** | ClientResult<string> |  |
| **GetSPHSiteXGeo(ClientRuntimeContext context)** | ClientResult<[SPHSiteReference](#sphsitereference-class)> |  |
| **GetTargetedSitesDetailsCurrentUserCanEditXGeo(ClientRuntimeContext context, IList<Guid> siteIds, bool stopRedirect)** | IList<[TargetedSiteDetails](#targetedsitedetails-class)> |  |
| **GetXgeoHomeSiteDetail(ClientRuntimeContext context, Guid siteId, string siteUrl)** | ClientResult<[HomeSitesDetails](#homesitesdetails-class)> |  |
| **IsCommSite(ClientRuntimeContext context, string siteUrl)** | ClientResult<bool> |  |
| **IsModernSiteWithHorizontalNav(ClientRuntimeContext context, string siteUrl)** | ClientResult<bool> |  |
| **IsValidHomeSite(ClientRuntimeContext context, string siteUrl)** | ClientResult<bool> |  |
| **RemoveDashboardFeature(ClientRuntimeContext context, string siteUrl)** | void |  |
| **SetSPHSite(string siteUrl, bool vivaConnectionsDefaultStart, bool isInDraftMode)** | ClientResult<Guid> |  |
| **ValidateHomeSiteCandidate(ClientRuntimeContext context, string siteUrl)** | ClientResult<[HomeSiteReference](#homesitereference-class)> |  |
## SPHSiteReference Class

Namespace: Microsoft.SharePoint.Client

Base class: [PortalAndOrgNewsSiteReference](#portalandorgnewssitereference-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **LogoUrl** | string |  |
| **Title** | string |  |
| **Url** | string |  |
| **TypeId** | string |  |
| **IsInDraftMode** | bool |  |
| **IsVivaBackend** | bool |  |
| **IsVivaHomeOptedOut** | bool |  |
| **SiteId** | Guid |  |
| **WebId** | Guid |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPImageItem Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Name** | string |  |
| **ServerRelativeUrl** | string |  |
| **UniqueId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPIndirectB2BCollabMode Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **NotAllowed** |  |
| **Allowed** |  |
## SPInvitationCreationResult Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Email** | string |  |
| **Error** | string |  |
| **InvitationLink** | string |  |
| **Succeeded** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPLargeOperation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **OperationType** | string |  |
| **ProgressPercentage** | double |  |
| **ResourceLocation** | string |  |
| **Status** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **SPLargeOperation(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SPLargeOperationPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **OperationType** | string |  |
| **ProgressPercentage** | string |  |
| **ResourceLocation** | string |  |
| **Status** | string |  |
## SPListItemVersionChange Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FieldTitle** | string |  |
| **NewValue** | string |  |
| **PreviousValue** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPListRule Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ActionParams** | string |  |
| **ActionType** | int |  |
| **Condition** | string |  |
| **CreateDate** | DateTime |  |
| **ID** | Guid |  |
| **IsActive** | bool |  |
| **LastModifiedBy** | [SPRuleUserInfo](#spruleuserinfo-class) |  |
| **LastModifiedDate** | DateTime |  |
| **Outcome** | string |  |
| **Owner** | string |  |
| **RuleTemplateId** | Guid |  |
| **Title** | string |  |
| **TriggerType** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPMigrationJobStatus Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **JobId** | Guid |  |
| **JobState** | [MigrationJobState](#migrationjobstate-enum) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **SPMigrationJobStatus(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SPMigrationJobStatusCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[SPMigrationJobStatus](#spmigrationjobstatus-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [SPMigrationJobStatus](#spmigrationjobstatus-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **SPMigrationJobStatusCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SPMigrationJobStatusPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **JobId** | string |  |
| **JobState** | string |  |
## SPMoveAndShareFileInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ItemPermissionableUserIds** | IList<int> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPNavigationFlags Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **OpenInNewWindow** |  |
| **IsOpenInNewWindowSet** |  |
## SPOpenBinaryOptions Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **MinimizeProcessing** |  |
| **Unprotected** |  |
| **SkipVirusScan** |  |
| **GetAsZipWithAltStreamsIfAvailable** |  |
| **ForceAVScanIfPreviouslyUnscanned** |  |
| **GetAsZipStreamBundleFriendly** |  |
| **SkipDisallowInfectedFileDownloadCheck** |  |
| **UseBlobManagerBindFailureHResult** |  |
| **AllowArchivedFileAccess** |  |
| **PreferNewStreamInterop** |  |
## SPPlaylist Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetSubscriberInfo(ClientRuntimeContext context, string listId)** | [SPPlaylist_Subscriber](#spplaylist-subscriber-class) |  |
| **Subscribe(ClientRuntimeContext context, string listId)** | void |  |
| **Unsubscribe(ClientRuntimeContext context, string listId)** | void |  |
## SPPlaylist_Subscriber Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **isUserSubscribed** | bool |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **SPPlaylist_Subscriber(ClientRuntimeContext context)** |  |
| **SPPlaylist_Subscriber(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SPPlaylist_SubscriberPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **isUserSubscribed** | string |  |
## SPResourceEntry Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **LCID** | int |  |
| **Value** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPResourceLCIDSource Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Invalid** |  |
| **Web** |  |
| **User** |  |
## SPRuleAction Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ActionParams** | IDictionary<string, string> |  |
| **ActionType** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPRuleUserInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Name** | string |  |
| **UserId** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPScriptSafeDomainsCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[ScriptSafeDomain](#scriptsafedomain-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [ScriptSafeDomain](#scriptsafedomain-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **SPScriptSafeDomainsCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Create([ScriptSafeDomainEntityData](#scriptsafedomainentitydata-class) parameters)** | [ScriptSafeDomain](#scriptsafedomain-class) |  |
| **GetByDomainName(string domainName)** | [ScriptSafeDomain](#scriptsafedomain-class) |  |
## SPSensivityLabelAssignmentMethod Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Standard** |  |
| **Privileged** |  |
| **Auto** |  |
## SPSiteMembershipIndicator Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **DefaultMembership** |  |
| **HasOutsideTeamMembership** |  |
| **HasExternalUserMembership** |  |
| **HasBothOutsideTeamAndExternalUserMembership** |  |
## SPSiteMoveState Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **NotStarted** |  |
| **InProgress** |  |
| **Complete** |  |
## SPTeamChannelCapabilities Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **HasOwningTeamAccess** | bool |  |
| **IndirectB2BCollabMode** | [SPIndirectB2BCollabMode](#spindirectb2bcollabmode-enum) |  |
| **IsB2BCollabEnabled** | bool |  |
| **IsB2BDirectConnectEnabled** | bool |  |
| **IsNextGenerationChannel** | bool |  |
| **SiteMembershipIndicator** | [SPSiteMembershipIndicator](#spsitemembershipindicator-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPTeamsChannelType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **PrivateChannel** |  |
| **SharedChannel** |  |
| **StandardChannel** |  |
## SPVariantThemeType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Neutral** |  |
| **Soft** |  |
| **Strong** |  |
## SPVirusCheckStatus Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Clean** |  |
| **Infected** |  |
| **InfectedCleanable** |  |
| **Cleaned** |  |
| **CleanFailed** |  |
| **Deleted** |  |
| **Timeout** |  |
## StorageMetrics Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AdditionalFileStreamSize** | long |  |
| **LastModified** | DateTime |  |
| **TotalFileCount** | long |  |
| **TotalFileStreamSize** | long |  |
| **TotalSize** | long |  |
| **VersionCount** | long |  |
| **VersionSize** | long |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **StorageMetrics(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## StorageMetricsPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AdditionalFileStreamSize** | string |  |
| **LastModified** | string |  |
| **TotalFileCount** | string |  |
| **TotalFileStreamSize** | string |  |
| **TotalSize** | string |  |
| **VersionCount** | string |  |
| **VersionSize** | string |  |
## SubwebQuery Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ConfigurationFilter** | int |  |
| **WebTemplateFilter** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SuggestedSitesParams Class

Namespace: Microsoft.SharePoint.Client

Base class: [BaseRequestParams](#baserequestparams-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **TypeId** | string |  |
| **Top** | int |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SyntexCustomModelDeploymentModelInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Format** | string |  |
| **Name** | string |  |
| **SourceAccount** | string |  |
| **Version** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SyntexCustomModelDeploymentProperties Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Capabilities** | IDictionary<string, string> |  |
| **Model** | [SyntexCustomModelDeploymentModelInfo](#syntexcustommodeldeploymentmodelinfo-class) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SyntexCustomModelEndpointType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **AzureOpenAI** |  |
| **AzureAIInference** |  |
| **AzureContentUnderstanding** |  |
## SyntexCustomModelScenario Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **DefaultScenario** |  |
| **AutofillColumns** |  |
## SyntexCustomModelSetting Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AnalyzerId** | string |  |
| **AzureResourceId** | string |  |
| **DeploymentName** | string |  |
| **DeploymentProperties** | [SyntexCustomModelDeploymentProperties](#syntexcustommodeldeploymentproperties-class) |  |
| **Endpoint** | string |  |
| **EndpointType** | [SyntexCustomModelEndpointType](#syntexcustommodelendpointtype-enum) |  |
| **IsDisabled** | bool |  |
| **TaskType** | [SyntexCustomModelTaskType](#syntexcustommodeltasktype-enum) |  |
| **UniqueId** | string |  |
| **UniqueName** | string |  |
| **Updated** | DateTime |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SyntexCustomModelTaskType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **ChatCompletion** |  |
| **VideoShotAnalyzer** |  |
## TabItem Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **name** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TargetedSiteDetails Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Audiences** | IList<[Audience](#audience-class)> |  |
| **IsInDraftMode** | bool |  |
| **IsVivaBackendSite** | bool |  |
| **SiteId** | Guid |  |
| **TargetedLicenseType** | [TargetedLicenseType](#targetedlicensetype-enum) |  |
| **Title** | string |  |
| **Url** | string |  |
| **VivaConnectionsDefaultStart** | bool |  |
| **WebId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TeamChannel Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **folderId** | Guid |  |
| **groupId** | int |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **TeamChannel(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## TeamChannelManager Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **AddTeamChannel(ClientRuntimeContext context, [ResourcePath](#resourcepath-class) parentFolderPath, [ResourcePath](#resourcepath-class) newFolderPath, string teamChannelUrl, bool privateChannel, int privateChannelGroupOwner)** | [TeamChannel](#teamchannel-class) |  |
| **ArchiveTeamChannelById(ClientRuntimeContext context, Guid folderId)** | ClientResult<bool> |  |
| **ArchiveTeamChannelByPath(ClientRuntimeContext context, [ResourcePath](#resourcepath-class) folderPath)** | ClientResult<bool> |  |
| **DemoteTeamChannelById(ClientRuntimeContext context, Guid folderId)** | ClientResult<bool> |  |
| **DemoteTeamChannelByPath(ClientRuntimeContext context, [ResourcePath](#resourcepath-class) folderPath)** | ClientResult<bool> |  |
| **GetConversations(ClientRuntimeContext context, string listUrl, int listItemId)** | ClientResult<string> |  |
| **ManageChannelCapabilities(ClientRuntimeContext context, [ManageChannelCapabilitiesRequest](#managechannelcapabilitiesrequest-class) request)** | void |  |
| **PromoteToTeamChannelById(ClientRuntimeContext context, Guid folderId, string teamChannelUrl, string channelName)** | ClientResult<bool> |  |
| **PromoteToTeamChannelByPath(ClientRuntimeContext context, [ResourcePath](#resourcepath-class) folderPath, string teamChannelUrl, string channelName)** | ClientResult<bool> |  |
| **SaveConversations(ClientRuntimeContext context, string listUrl, int listItemId, string updatedConversationsObject)** | void |  |
| **StampLWGIdOnPrivateChannelSite(ClientRuntimeContext context, Guid idLWG)** | ClientResult<bool> |  |
| **UnarchiveTeamChannelById(ClientRuntimeContext context, Guid folderId)** | ClientResult<bool> |  |
| **UnarchiveTeamChannelByPath(ClientRuntimeContext context, [ResourcePath](#resourcepath-class) folderPath)** | ClientResult<bool> |  |
| **UnstampLWGIdOnPrivateChannelSite(ClientRuntimeContext context)** | ClientResult<bool> |  |
## TeamChannelPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **folderId** | string |  |
| **groupId** | string |  |
## TeamSiteData Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ErrorTag** | uint |  |
| **HeaderColorIndexInDarkMode** | int |  |
| **HeaderColorIndexInLightMode** | int |  |
| **HeaderEmphasis** | [SPVariantThemeType](#spvariantthemetype-enum) |  |
| **HubSiteId** | Guid |  |
| **SiteUrl** | string |  |
| **TenantInstanceId** | Guid |  |
| **ThemeToken** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **TeamSiteData(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## TeamSiteDataPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **ErrorTag** | string |  |
| **HeaderColorIndexInDarkMode** | string |  |
| **HeaderColorIndexInLightMode** | string |  |
| **HeaderEmphasis** | string |  |
| **HubSiteId** | string |  |
| **SiteUrl** | string |  |
| **TenantInstanceId** | string |  |
| **ThemeToken** | string |  |
## TemplateController Class

Namespace: Microsoft.SharePoint.Client



## TemplateFileType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **StandardPage** |  |
| **WikiPage** |  |
| **FormPage** |  |
| **ClientSidePage** |  |
| **Invalid** |  |
## TemplateMetaData Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Placeholders** | IEnumerable<[Placeholder](#placeholder-class)> |  |
| **ServerRedirectedEmbedUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TemplatizationMetaData Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FileInfo** | [ContentAssemblyFileInfo](#contentassemblyfileinfo-class) |  |
| **IsTemplateViewDefault** | bool |  |
| **PlaceholderColumnTypeInfo** | IList<[ColumnTypeInfo](#columntypeinfo-class)> |  |
| **Placeholders** | IEnumerable<[PlaceholderV2](#placeholderv2-class)> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TemporaryFolderFileInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DummyFileUrl** | string |  |
| **ServerRedirectedEmbedUrl** | string |  |
| **TemporaryFileUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TenantAppInformation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AppPrincipalId** | string |  |
| **AppWebFullUrl** | string |  |
| **CreationTime** | DateTime |  |
| **IconAbsoluteUrl** | string |  |
| **IconFallbackAbsoluteUrl** | string |  |
| **Id** | Guid |  |
| **LaunchUrl** | string |  |
| **PackageFingerprint** | byte[] |  |
| **ProductId** | Guid |  |
| **RemoteAppUrl** | string |  |
| **Status** | [AppInstanceStatus](#appinstancestatus-enum) |  |
| **Title** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TenantAppInstance Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Id** | Guid |  |
| **SiteId** | Guid |  |
| **WebId** | Guid |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **TenantAppInstance(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## TenantAppInstancePropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Id** | string |  |
| **SiteId** | string |  |
| **WebId** | string |  |
## TenantAppUtility Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetAppDetails(ClientRuntimeContext context, [Web](#web-class) web, [TenantAppInstance](#tenantappinstance-class) tenantAppInstance)** | [AppDetails](#appdetails-class) |  |
| **GetAppIcon(ClientRuntimeContext context, [Web](#web-class) web, Guid appInstanceId, byte[] packageFingerprint)** | [AppIconInfo](#appiconinfo-class) |  |
| **GetAppPermissionDescriptions(ClientRuntimeContext context, [Web](#web-class) web, [TenantAppInstance](#tenantappinstance-class) tenantAppInstance)** | ClientArrayResult<string> |  |
| **GetTenantAppInformationCollection(ClientRuntimeContext context, [Web](#web-class) web, int lcid)** | IList<[TenantAppInformation](#tenantappinformation-class)> |  |
| **GetTenantAppInstance(ClientRuntimeContext context, [Web](#web-class) web, Guid appInstance)** | [TenantAppInstance](#tenantappinstance-class) |  |
## TenantDataLossPreventionQuarantineSettings Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **QuarantineLocation** | string |  |
| **TombstoneText** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **TenantDataLossPreventionQuarantineSettings(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## TenantDataLossPreventionQuarantineSettingsPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **QuarantineLocation** | string |  |
| **TombstoneText** | string |  |
## TenantSettings Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CorporateCatalogUrl** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **TenantSettings(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **ClearCorporateCatalog()** | void |  |
| **GetCurrent(ClientRuntimeContext Context)** | [TenantSettings](#tenantsettings-class) |  |
| **GetDataAccessGovernanceReportConfig()** | ClientResult<string> |  |
| **SetCorporateCatalog(string url)** | void |  |
## TenantSettingsPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **CorporateCatalogUrl** | string |  |
## TenantThemes Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **hideDefaultThemes** | bool |  |
| **themeData** | IList<[ThemeData](#themedata-class)> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ThemeData Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **editable** | bool |  |
| **id** | int |  |
| **isThemesV2** | bool |  |
| **isVisible** | bool |  |
| **name** | string |  |
| **source** | [ThemeSource](#themesource-enum) |  |
| **themeJson** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ThemeInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AccessibleDescription** | string |  |
| **ThemeBackgroundImageUri** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ThemeInfo(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetThemeFontByName(string name, uint lcid)** | ClientResult<string> |  |
| **GetThemeShadeByName(string name)** | ClientResult<string> |  |
## ThemeInfoPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AccessibleDescription** | string |  |
| **ThemeBackgroundImageUri** | string |  |
## ThemeSource Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **PowerShellOrRest** |  |
| **BrandCenter** |  |
## ThreadEngagementData Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **commentCount** | int |  |
| **likeCount** | int |  |
| **reactionCount** | int |  |
| **status** | string |  |
| **threadId** | string |  |
| **viewerReaction** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TimeZone Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Description** | string |  |
| **Id** | int |  |
| **Information** | [TimeZoneInformation](#timezoneinformation-class) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **TimeZone(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **LocalTimeToUTC(DateTime date)** | ClientResult<DateTime> |  |
| **SetId(int id)** | void |  |
| **UTCToLocalTime(DateTime date)** | ClientResult<DateTime> |  |
## TimeZoneCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[TimeZone](#timezone-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [TimeZone](#timezone-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **TimeZoneCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetById(int id)** | [TimeZone](#timezone-class) |  |
## TimeZoneInformation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Bias** | int |  |
| **DaylightBias** | int |  |
| **StandardBias** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TimeZonePropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Description** | string |  |
| **Id** | string |  |
| **Information** | string |  |
## UpdateAgreementESignConfigPayload Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AgreementId** | string |  |
| **AgreementUrl** | string |  |
| **DocumentId** | string |  |
| **eSignStatus** | string |  |
| **MoveStateToInESign** | bool |  |
| **RequestorEmail** | string |  |
| **SignersEmail** | string[] |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## UpdateAgreementMetaDataPayload Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FileUrl** | string |  |
| **MarkAsTerminationLetter** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## UpdateAgreementStatePayload Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AgreementUrl** | string |  |
| **CurrentState** | [SPAgreementState](#spagreementstate-enum) |  |
| **NextState** | [SPAgreementState](#spagreementstate-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## UpdateTemplateInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **NewName** | string |  |
| **Operation** | int |  |
| **Placeholders** | IEnumerable<[Placeholder](#placeholder-class)> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## UpdateTemplateInfoV2 Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DeletedPlaceholderColumnIds** | IEnumerable<string> |  |
| **NewName** | string |  |
| **Operation** | int |  |
| **Placeholders** | IEnumerable<[PlaceholderV2](#placeholderv2-class)> |  |
| **SetTemplateViewAsDefaultView** | bool |  |
| **Url** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## UpdateUploadedAgreementMetadataPayload Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AgreementNumber** | string |  |
| **AgreementUrl** | string |  |
| **Category** | string |  |
| **Country** | string |  |
| **IsDraft** | bool |  |
| **IsExistingAgreement** | bool |  |
| **Language** | string |  |
| **State** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## UpgradeInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ErrorFile** | string |  |
| **Errors** | int |  |
| **LastUpdated** | DateTime |  |
| **LogFile** | string |  |
| **RequestDate** | DateTime |  |
| **RetryCount** | int |  |
| **StartTime** | DateTime |  |
| **Status** | [UpgradeStatus](#upgradestatus-enum) |  |
| **UpgradeType** | [UpgradeType](#upgradetype-enum) |  |
| **Warnings** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## UpgradeStatus Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **InProgress** |  |
| **Failed** |  |
| **Completed** |  |
## UpgradeType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **BuildUpgrade** |  |
| **VersionUpgrade** |  |
## UploadDocumentInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AgreementLibraryId** | string |  |
| **FileItemId** | int |  |
| **FileName** | string |  |
| **FileServerRedirectedEmbedUrl** | string |  |
| **FileServerRelativeUrl** | string |  |
| **FileUniqueId** | string |  |
| **FolderItemId** | int |  |
| **FolderServerRelativeUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## UrlFieldFormatType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Hyperlink** |  |
| **Image** |  |
## UrlTarget Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **NewWindow** |  |
| **CurrentWindow** |  |
## UrlZone Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **DefaultZone** |  |
| **Intranet** |  |
| **Internet** |  |
| **Custom** |  |
| **Extranet** |  |
## UsageInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Bandwidth** | long |  |
| **DiscussionStorage** | long |  |
| **Hits** | long |  |
| **Storage** | long |  |
| **StoragePercentageUsed** | double |  |
| **Visits** | long |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## User Class

Namespace: Microsoft.SharePoint.Client

Base class: [Principal](#principal-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **AadObjectId** | [UserIdInfo](#useridinfo-class) |  |
| **Alerts** | [AlertCollection](#alertcollection-class) |  |
| **Email** | string |  |
| **EmailWithFallback** | string |  |
| **Expiration** | string |  |
| **Groups** | [GroupCollection](#groupcollection-class) |  |
| **HexCid** | string |  |
| **IsEmailAuthenticationGuestUser** | bool |  |
| **IsShareByEmailGuestUser** | bool |  |
| **IsSiteAdmin** | bool |  |
| **UserId** | [UserIdInfo](#useridinfo-class) |  |
| **UserIdentityType** | int |  |
| **UserPrincipalName** | string |  |
| **Id** | int |  |
| **IsHiddenInUI** | bool |  |
| **LoginName** | string |  |
| **Title** | string |  |
| **PrincipalType** | [PrincipalType](#principaltype-enum) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **User(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Expire()** | void |  |
| **Update()** | void |  |
## UserCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[User](#user-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [User](#user-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **UserCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Add([UserCreationInformation](#usercreationinformation-class) parameters)** | [User](#user-class) |  |
| **AddUser([User](#user-class) user)** | [User](#user-class) |  |
| **GetByEmail(string emailAddress)** | [User](#user-class) |  |
| **GetById(int id)** | [User](#user-class) |  |
| **GetByLoginName(string loginName)** | [User](#user-class) |  |
| **GetByObjectId(Guid objectId)** | [User](#user-class) |  |
| **GetByPuid(string puid)** | [User](#user-class) |  |
| **Remove([User](#user-class) user)** | void |  |
| **RemoveById(int id)** | void |  |
| **RemoveByLoginName(string loginName)** | void |  |
## UserCreationInformation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Email** | string |  |
| **LoginName** | string |  |
| **Title** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## UserCustomAction Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ClientSideComponentId** | Guid |  |
| **ClientSideComponentProperties** | string |  |
| **CommandUIExtension** | string |  |
| **Description** | string |  |
| **DescriptionResource** | [UserResource](#userresource-class) |  |
| **Group** | string |  |
| **HostProperties** | string |  |
| **Id** | Guid |  |
| **ImageUrl** | string |  |
| **Location** | string |  |
| **Name** | string |  |
| **RegistrationId** | string |  |
| **RegistrationType** | [UserCustomActionRegistrationType](#usercustomactionregistrationtype-enum) |  |
| **Rights** | [BasePermissions](#basepermissions-class) |  |
| **Scope** | [UserCustomActionScope](#usercustomactionscope-enum) |  |
| **ScriptBlock** | string |  |
| **ScriptSrc** | string |  |
| **Sequence** | int |  |
| **Title** | string |  |
| **TitleResource** | [UserResource](#userresource-class) |  |
| **Url** | string |  |
| **VersionOfUserCustomAction** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **UserCustomAction(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **DeleteObject()** | void |  |
| **Update()** | void |  |
## UserCustomActionCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[UserCustomAction](#usercustomaction-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [UserCustomAction](#usercustomaction-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **UserCustomActionCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Add()** | [UserCustomAction](#usercustomaction-class) |  |
| **Clear()** | void |  |
| **GetById(Guid id)** | [UserCustomAction](#usercustomaction-class) |  |
## UserCustomActionObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **DescriptionResource** | string |  |
| **TitleResource** | string |  |
## UserCustomActionPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **ClientSideComponentId** | string |  |
| **ClientSideComponentProperties** | string |  |
| **CommandUIExtension** | string |  |
| **Description** | string |  |
| **Group** | string |  |
| **HostProperties** | string |  |
| **Id** | string |  |
| **ImageUrl** | string |  |
| **Location** | string |  |
| **Name** | string |  |
| **RegistrationId** | string |  |
| **RegistrationType** | string |  |
| **Rights** | string |  |
| **Scope** | string |  |
| **ScriptBlock** | string |  |
| **ScriptSrc** | string |  |
| **Sequence** | string |  |
| **Title** | string |  |
| **Url** | string |  |
| **VersionOfUserCustomAction** | string |  |
## UserCustomActionRegistrationType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **List** |  |
| **ContentType** |  |
| **ProgId** |  |
| **FileType** |  |
## UserCustomActionScope Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Site** |  |
| **Web** |  |
| **List** |  |
## UserIdInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **NameId** | string |  |
| **NameIdIssuer** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## UserObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Alerts** | string |  |
| **Groups** | string |  |
## UserPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AadObjectId** | string |  |
| **Email** | string |  |
| **EmailWithFallback** | string |  |
| **Expiration** | string |  |
| **HexCid** | string |  |
| **IsEmailAuthenticationGuestUser** | string |  |
| **IsShareByEmailGuestUser** | string |  |
| **IsSiteAdmin** | string |  |
| **UserId** | string |  |
| **UserIdentityType** | string |  |
| **UserPrincipalName** | string |  |
## UserResource Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **UserResource(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetResourceEntries()** | IList<[SPResourceEntry](#spresourceentry-class)> |  |
| **GetValueForUICulture(string cultureName)** | ClientResult<string> |  |
| **SetValueForUICulture(string cultureName, string value)** | void |  |
## UserResourceScope Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Web** |  |
| **List** |  |
## UserResourceType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **SingleLine** |  |
| **MultiLine** |  |
## UserSharingCapabilities Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **CanShareInternally** |  |
| **CanShareExternally** |  |
| **CanUseAnonymousReadonlyLink** |  |
| **CanUseReadonlyLink** |  |
| **CanManageAnonymousReadonlyLink** |  |
| **CanManageReadonlyLink** |  |
| **CanUseAnonymousReadWriteLink** |  |
| **CanUseReadWriteLink** |  |
| **CanManageAnonymousReadWriteLink** |  |
| **CanManageReadWriteLink** |  |
| **CanUseOrganizationReadonlyLink** |  |
| **CanManageOrganizationReadonlyLink** |  |
| **CanUseOrganizationReadWriteLink** |  |
| **CanManageOrganizationReadWriteLink** |  |
| **CanUsePeopleSharingReadonlyLink** |  |
| **CanManagePeopleSharingReadonlyLink** |  |
| **CanUsePeopleSharingReadWriteLink** |  |
| **CanManagePeopleSharingReadWriteLink** |  |
| **CanUseAnonymousManageListLink** |  |
| **CanUseManageListLink** |  |
| **CanManageAnonymousManageListLink** |  |
| **CanManageManageListLink** |  |
| **CanUseOrganizationManageListLink** |  |
| **CanManageOrganizationManageListLink** |  |
| **CanUsePeopleSharingManageListLink** |  |
| **CanManagePeopleSharingManageListLink** |  |
| **CanDeleteAnonymousReadonlyLink** |  |
| **CanDeleteReadonlyLink** |  |
| **CanDeleteAnonymousReadWriteLink** |  |
| **CanDeleteReadWriteLink** |  |
| **CanDeleteAnonymousManageListLink** |  |
| **CanDeleteManageListLink** |  |
| **CanDeleteOrganizationReadonlyLink** |  |
| **CanDeleteOrganizationReadWriteLink** |  |
| **CanDeleteOrganizationManageListLink** |  |
| **CanDeletePeopleSharingReadonlyLink** |  |
| **CanDeletePeopleSharingReadWriteLink** |  |
| **CanDeletePeopleSharingManageListLink** |  |
| **CanShareToExistingGuests** |  |
## ValidationActionType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Add** |  |
| **Edit** |  |
## VersionPolicyManager Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DefaultExpireAfterDays** | int |  |
| **DefaultTrimMode** | [VersionPolicyTrimMode](#versionpolicytrimmode-enum) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **VersionPolicyManager(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## VersionPolicyManagerPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **DefaultExpireAfterDays** | string |  |
| **DefaultTrimMode** | string |  |
## VersionPolicySelectionParameters Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FileTypesSelected** | string[] |  |
| **SelectAllFileTypes** | bool |  |
| **SelectDefault** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## VersionPolicyTrimMode Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **NoExpiration** |  |
| **ExpireAfter** |  |
| **AutoExpiration** |  |
| **Other** |  |
## View Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Aggregations** | string |  |
| **AggregationsStatus** | string |  |
| **AssociatedContentTypeId** | string |  |
| **BaseViewId** | string |  |
| **CalendarViewStyles** | string |  |
| **ColumnWidth** | string |  |
| **ContentTypeId** | [ContentTypeId](#contenttypeid-class) |  |
| **CustomFormatter** | string |  |
| **DefaultView** | bool |  |
| **DefaultViewForContentType** | bool |  |
| **EditorModified** | bool |  |
| **Formats** | string |  |
| **GridInitInfo** | [GridInitInfoType](#gridinitinfotype-class) |  |
| **GridLayout** | string |  |
| **Hidden** | bool |  |
| **HtmlSchemaXml** | string |  |
| **Id** | Guid |  |
| **ImageUrl** | string |  |
| **IncludeRootFolder** | bool |  |
| **ViewJoins** | string |  |
| **JSLink** | string |  |
| **ListViewXml** | string |  |
| **Method** | string |  |
| **MobileDefaultView** | bool |  |
| **MobileView** | bool |  |
| **ModerationType** | string |  |
| **NewDocumentTemplates** | string |  |
| **OrderedView** | bool |  |
| **Paged** | bool |  |
| **PageRenderType** | [ListPageRenderType](#listpagerendertype-enum) |  |
| **PersonalView** | bool |  |
| **ViewProjectedFields** | string |  |
| **ViewQuery** | string |  |
| **ReadOnlyView** | bool |  |
| **RequiresClientIntegration** | bool |  |
| **RowLimit** | uint |  |
| **Scope** | [ViewScope](#viewscope-enum) |  |
| **ServerRelativePath** | [ResourcePath](#resourcepath-class) |  |
| **ServerRelativeUrl** | string |  |
| **StyleId** | string |  |
| **TabularView** | bool |  |
| **Threaded** | bool |  |
| **Title** | string |  |
| **Toolbar** | string |  |
| **ToolbarTemplateName** | string |  |
| **ViewType** | string |  |
| **ViewData** | string |  |
| **ViewFields** | [ViewFieldCollection](#viewfieldcollection-class) |  |
| **ViewType2** | string |  |
| **VisualizationInfo** | [Visualization](#visualization-class) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **View(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **DeleteObject()** | void |  |
| **RenderAsHtml()** | ClientResult<string> |  |
| **Update()** | void |  |
## ViewCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[View](#view-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [View](#view-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ViewCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Add([ViewCreationInformation](#viewcreationinformation-class) parameters)** | [View](#view-class) |  |
| **GetById(Guid guidId)** | [View](#view-class) |  |
| **GetByTitle(string strTitle)** | [View](#view-class) |  |
## ViewCreationInformation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AssociatedContentTypeId** | string |  |
| **baseViewId** | int |  |
| **CalendarViewStyles** | string |  |
| **ColumnWidth** | string |  |
| **CustomFormatter** | string |  |
| **Paged** | bool |  |
| **PersonalView** | bool |  |
| **Query** | string |  |
| **RowLimit** | uint |  |
| **SetAsDefaultView** | bool |  |
| **Title** | string |  |
| **ViewData** | string |  |
| **ViewFields** | string[] |  |
| **ViewTypeKind** | [ViewType](#viewtype-enum) |  |
| **ViewType2** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ViewFieldCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<string>



### Properties

| Name | Type | Summary |
|---|---|---|
| **SchemaXml** | string |  |
| **Item** | string |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ViewFieldCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Add(string strField)** | void |  |
| **MoveFieldTo(string field, int index)** | void |  |
| **Remove(string strField)** | void |  |
| **RemoveAll()** | void |  |
## ViewFieldCollectionPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **SchemaXml** | string |  |
## ViewObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **ViewFields** | string |  |
## ViewPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Aggregations** | string |  |
| **AggregationsStatus** | string |  |
| **AssociatedContentTypeId** | string |  |
| **BaseViewId** | string |  |
| **CalendarViewStyles** | string |  |
| **ColumnWidth** | string |  |
| **ContentTypeId** | string |  |
| **CustomFormatter** | string |  |
| **DefaultView** | string |  |
| **DefaultViewForContentType** | string |  |
| **EditorModified** | string |  |
| **Formats** | string |  |
| **GridInitInfo** | string |  |
| **GridLayout** | string |  |
| **Hidden** | string |  |
| **HtmlSchemaXml** | string |  |
| **Id** | string |  |
| **ImageUrl** | string |  |
| **IncludeRootFolder** | string |  |
| **ViewJoins** | string |  |
| **JSLink** | string |  |
| **ListViewXml** | string |  |
| **Method** | string |  |
| **MobileDefaultView** | string |  |
| **MobileView** | string |  |
| **ModerationType** | string |  |
| **NewDocumentTemplates** | string |  |
| **OrderedView** | string |  |
| **Paged** | string |  |
| **PageRenderType** | string |  |
| **PersonalView** | string |  |
| **ViewProjectedFields** | string |  |
| **ViewQuery** | string |  |
| **ReadOnlyView** | string |  |
| **RequiresClientIntegration** | string |  |
| **RowLimit** | string |  |
| **Scope** | string |  |
| **ServerRelativePath** | string |  |
| **ServerRelativeUrl** | string |  |
| **StyleId** | string |  |
| **TabularView** | string |  |
| **Threaded** | string |  |
| **Title** | string |  |
| **Toolbar** | string |  |
| **ToolbarTemplateName** | string |  |
| **ViewType** | string |  |
| **ViewData** | string |  |
| **ViewType2** | string |  |
| **VisualizationInfo** | string |  |
## ViewScope Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **DefaultValue** |  |
| **Recursive** |  |
| **RecursiveAll** |  |
| **FilesOnly** |  |
## ViewType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Html** |  |
| **Grid** |  |
| **Recurrence** |  |
| **Chart** |  |
| **Calendar** |  |
| **Gantt** |  |
## Visualization Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DefaultScreen** | [VisualizationStyleSet](#visualizationstyleset-class) |  |
| **DetailView** | [VisualizationStyleSet](#visualizationstyleset-class) |  |
| **MediumScreen** | [VisualizationStyleSet](#visualizationstyleset-class) |  |
| **SmallScreen** | [VisualizationStyleSet](#visualizationstyleset-class) |  |
| **VisualizationAppInfo** | [VisualizationAppInfo](#visualizationappinfo-class) |  |
| **VisualizationType** | [VisualizationType](#visualizationtype-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## VisualizationAppInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DesignUri** | string |  |
| **Id** | Guid |  |
| **RuntimeUri** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## VisualizationAppMappedViewCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[View](#view-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [View](#view-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **VisualizationAppMappedViewCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## VisualizationAppSynchronizationResult Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AppMappedViews** | [VisualizationAppMappedViewCollection](#visualizationappmappedviewcollection-class) |  |
| **SynchronizationData** | string |  |
| **SynchronizationStatus** | [VisualizationAppSynchronizationStatus](#visualizationappsynchronizationstatus-enum) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **VisualizationAppSynchronizationResult(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## VisualizationAppSynchronizationResultObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AppMappedViews** | string |  |
## VisualizationAppSynchronizationResultPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **SynchronizationData** | string |  |
| **SynchronizationStatus** | string |  |
## VisualizationAppSynchronizationStatus Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Success** |  |
| **NotFound** |  |
| **Forbidden** |  |
| **TimeOut** |  |
| **UnexpectedError** |  |
| **BadRequest** |  |
| **Suspended** |  |
| **JobFinish** |  |
## VisualizationAppTarget Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **RichClient** |  |
| **Browser** |  |
## VisualizationField Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **InternalName** | string |  |
| **Style** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## VisualizationStyleSet Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AspectRatio** | string |  |
| **BackgroundColor** | string |  |
| **Fields** | IList<[VisualizationField](#visualizationfield-class)> |  |
| **MinHeight** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## VisualizationType Enum

Namespace: Microsoft.SharePoint.Client



### Values

| Name | Summary |
|---|---|
| **Standard** |  |
| **Custom** |  |
| **VisualizationApp** |  |
## VivaConnectionsLicense Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **IsTenantEnabled** | bool |  |
| **IsUserEnabled** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## VivaConnectionsUrlConfiguration Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ContentUrl** | string |  |
| **DashboardNotConfiguredWarning** | string |  |
| **GlobalNavNotConfiguredWarning** | string |  |
| **NotHomeSiteUrlWarning** | string |  |
| **SearchUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## Web Class

Namespace: Microsoft.SharePoint.Client

Base class: [SecurableObject](#securableobject-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **AccessRequestListUrl** | string |  |
| **AccessRequestSiteDescription** | string |  |
| **Acronym** | string |  |
| **Alerts** | [AlertCollection](#alertcollection-class) |  |
| **AllowAutomaticASPXPageIndexing** | bool |  |
| **AllowCreateDeclarativeWorkflowForCurrentUser** | bool |  |
| **AllowDesignerForCurrentUser** | bool |  |
| **AllowMasterPageEditingForCurrentUser** | bool |  |
| **AllowRevertFromTemplateForCurrentUser** | bool |  |
| **AllowRssFeeds** | bool |  |
| **AllowSaveDeclarativeWorkflowAsTemplateForCurrentUser** | bool |  |
| **AllowSavePublishDeclarativeWorkflowForCurrentUser** | bool |  |
| **AllProperties** | [PropertyValues](#propertyvalues-class) |  |
| **AlternateCssUrl** | string |  |
| **AppInstanceId** | Guid |  |
| **AppTiles** | [AppTileCollection](#apptilecollection-class) |  |
| **AssociatedMemberGroup** | [Group](#group-class) |  |
| **AssociatedOwnerGroup** | [Group](#group-class) |  |
| **AssociatedVisitorGroup** | [Group](#group-class) |  |
| **Author** | [User](#user-class) |  |
| **AvailableContentTypes** | [ContentTypeCollection](#contenttypecollection-class) |  |
| **AvailableFields** | [FieldCollection](#fieldcollection-class) |  |
| **CanModernizeHomepage** | [ModernizeHomepageResult](#modernizehomepageresult-class) |  |
| **ClassicWelcomePage** | string |  |
| **CommentsOnSitePagesDisabled** | bool |  |
| **Configuration** | short |  |
| **ContainsConfidentialInfo** | bool |  |
| **ContentTypes** | [ContentTypeCollection](#contenttypecollection-class) |  |
| **Created** | DateTime |  |
| **CurrentChangeToken** | [ChangeToken](#changetoken-class) |  |
| **CurrentUser** | [User](#user-class) |  |
| **CustomMasterUrl** | string |  |
| **CustomSiteActionsDisabled** | bool |  |
| **DataLeakagePreventionStatusInfo** | [SPDataLeakagePreventionStatusInfo](#spdataleakagepreventionstatusinfo-class) |  |
| **Description** | string |  |
| **DescriptionForExistingLanguage** | string |  |
| **DescriptionResource** | [UserResource](#userresource-class) |  |
| **DescriptionTranslations** | IEnumerable<[SPResourceEntry](#spresourceentry-class)> |  |
| **DesignerDownloadUrlForCurrentUser** | string |  |
| **DesignPackageId** | Guid |  |
| **DisableAppViews** | bool |  |
| **DisableFlows** | bool |  |
| **DisableRecommendedItems** | bool |  |
| **DocumentLibraryCalloutOfficeWebAppPreviewersDisabled** | bool |  |
| **EffectiveBasePermissions** | [BasePermissions](#basepermissions-class) |  |
| **EnableMinimalDownload** | bool |  |
| **EventReceivers** | [EventReceiverDefinitionCollection](#eventreceiverdefinitioncollection-class) |  |
| **ExcludeFromOfflineClient** | bool |  |
| **Features** | [FeatureCollection](#featurecollection-class) |  |
| **Fields** | [FieldCollection](#fieldcollection-class) |  |
| **Folders** | [FolderCollection](#foldercollection-class) |  |
| **FontOptionForSiteFooterNav** | [FontOption](#fontoption-class) |  |
| **FontOptionForSiteFooterTitle** | [FontOption](#fontoption-class) |  |
| **FontOptionForSiteNav** | [FontOption](#fontoption-class) |  |
| **FontOptionForSiteTitle** | [FontOption](#fontoption-class) |  |
| **FooterAlignment** | [FooterAlignment](#footeralignment-enum) |  |
| **FooterBackgroundFocalPoint** | [SPFocalPoint](#spfocalpoint-class) |  |
| **FooterBlur** | int |  |
| **FooterColorIndexInDarkMode** | int |  |
| **FooterColorIndexInLightMode** | int |  |
| **FooterEmphasis** | [FooterVariantThemeType](#footervariantthemetype-enum) |  |
| **FooterEnabled** | bool |  |
| **FooterLayout** | [FooterLayoutType](#footerlayouttype-enum) |  |
| **FooterOverlayColor** | [OverlayColorType](#overlaycolortype-enum) |  |
| **FooterOverlayGradientDirection** | [OverlayGradientDirection](#overlaygradientdirection-enum) |  |
| **FooterOverlayOpacity** | int |  |
| **HasFooterBackgroundImage** | bool |  |
| **HasHeaderBackgroundImage** | bool |  |
| **HasWebTemplateExtension** | bool |  |
| **HeaderColorIndexInDarkMode** | int |  |
| **HeaderColorIndexInLightMode** | int |  |
| **HeaderEmphasis** | [SPVariantThemeType](#spvariantthemetype-enum) |  |
| **HeaderLayout** | [HeaderLayoutType](#headerlayouttype-enum) |  |
| **HeaderOverlayColor** | [OverlayColorType](#overlaycolortype-enum) |  |
| **HeaderOverlayGradientDirection** | [OverlayGradientDirection](#overlaygradientdirection-enum) |  |
| **HeaderOverlayOpacity** | int |  |
| **HideTitleInHeader** | bool |  |
| **HorizontalQuickLaunch** | bool |  |
| **HostedApps** | [HostedAppsManager](#hostedappsmanager-class) |  |
| **Id** | Guid |  |
| **IsEduClass** | bool |  |
| **IsEduClassProvisionChecked** | bool |  |
| **IsEduClassProvisionPending** | bool |  |
| **IsHomepageModernized** | bool |  |
| **IsMultilingual** | bool |  |
| **IsProvisioningComplete** | bool |  |
| **IsRevertHomepageLinkHidden** | bool |  |
| **Language** | uint |  |
| **LastItemModifiedDate** | DateTime |  |
| **LastItemUserModifiedDate** | DateTime |  |
| **Lists** | [ListCollection](#listcollection-class) |  |
| **ListTemplates** | [ListTemplateCollection](#listtemplatecollection-class) |  |
| **LogoAlignment** | [LogoAlignment](#logoalignment-enum) |  |
| **MasterUrl** | string |  |
| **MegaMenuEnabled** | bool |  |
| **MembersCanShare** | bool |  |
| **NavAudienceTargetingEnabled** | bool |  |
| **Navigation** | [Navigation](#navigation-class) |  |
| **NextStepsFirstRunEnabled** | bool |  |
| **NoCrawl** | bool |  |
| **NotificationsInOneDriveForBusinessEnabled** | bool |  |
| **NotificationsInSharePointEnabled** | bool |  |
| **ObjectCacheEnabled** | bool |  |
| **OverwriteTranslationsOnChange** | bool |  |
| **ParentWeb** | [WebInformation](#webinformation-class) |  |
| **ResourcePath** | [ResourcePath](#resourcepath-class) |  |
| **PreviewFeaturesEnabled** | bool |  |
| **PrimaryColor** | string |  |
| **PushNotificationSubscribers** | [PushNotificationSubscriberCollection](#pushnotificationsubscribercollection-class) |  |
| **QuickLaunchEnabled** | bool |  |
| **RecycleBin** | [RecycleBinItemCollection](#recyclebinitemcollection-class) |  |
| **RecycleBinEnabled** | bool |  |
| **RegionalSettings** | [RegionalSettings](#regionalsettings-class) |  |
| **RelatedHubSiteIds** | string |  |
| **RequestAccessEmail** | string |  |
| **RoleDefinitions** | [RoleDefinitionCollection](#roledefinitioncollection-class) |  |
| **RootFolder** | [Folder](#folder-class) |  |
| **SaveSiteAsTemplateEnabled** | bool |  |
| **SearchBoxInNavBar** | [SearchBoxInNavBarType](#searchboxinnavbartype-enum) |  |
| **SearchBoxPlaceholderText** | string |  |
| **SearchScope** | [SearchScopeType](#searchscopetype-enum) |  |
| **ServerRelativePath** | [ResourcePath](#resourcepath-class) |  |
| **ServerRelativeUrl** | string |  |
| **ShouldExtendHeaderBgImageToNav** | string |  |
| **ShowUrlStructureForCurrentUser** | bool |  |
| **SiteCollectionAppCatalog** | [SiteCollectionCorporateCatalogAccessor](#sitecollectioncorporatecatalogaccessor-class) |  |
| **SiteGroups** | [GroupCollection](#groupcollection-class) |  |
| **SiteLogoDescription** | string |  |
| **SiteLogoUrl** | string |  |
| **SiteUserInfoList** | [List](#list-class) |  |
| **SiteUsers** | [UserCollection](#usercollection-class) |  |
| **SupportedUILanguageIds** | IEnumerable<int> |  |
| **SyndicationEnabled** | bool |  |
| **TenantAdminMembersCanShare** | [SharingState](#sharingstate-enum) |  |
| **TenantAppCatalog** | [TenantCorporateCatalogAccessor](#tenantcorporatecatalogaccessor-class) |  |
| **TenantTagPolicyEnabled** | bool |  |
| **ThemeApplicationActionHistory** | string |  |
| **ThemedCssFolderUrl** | string |  |
| **ThemeInfo** | [ThemeInfo](#themeinfo-class) |  |
| **ThirdPartyMdmEnabled** | bool |  |
| **Title** | string |  |
| **TitleForExistingLanguage** | string |  |
| **TitleResource** | [UserResource](#userresource-class) |  |
| **TitleTranslations** | IEnumerable<[SPResourceEntry](#spresourceentry-class)> |  |
| **TreeViewEnabled** | bool |  |
| **UIVersion** | int |  |
| **UIVersionConfigurationEnabled** | bool |  |
| **Url** | string |  |
| **UseAccessRequestDefault** | bool |  |
| **UserCustomActions** | [UserCustomActionCollection](#usercustomactioncollection-class) |  |
| **Webs** | [WebCollection](#webcollection-class) |  |
| **WebTemplate** | string |  |
| **WebTemplateConfiguration** | string |  |
| **WebTemplatesGalleryFirstRunEnabled** | bool |  |
| **WelcomePage** | string |  |
| **WorkflowAssociations** | [WorkflowAssociationCollection](#workflowassociationcollection-class) |  |
| **WorkflowTemplates** | [WorkflowTemplateCollection](#workflowtemplatecollection-class) |  |
| **FirstUniqueAncestorSecurableObject** | [SecurableObject](#securableobject-class) |  |
| **HasUniqueRoleAssignments** | bool |  |
| **RoleAssignments** | [RoleAssignmentCollection](#roleassignmentcollection-class) |  |
| **ShieldAddRoleAssignmentPushdown** | bool |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **Web(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **AddPlaceholderUser(string listId, string placeholderText)** | ClientResult<Guid> |  |
| **AddSupportedUILanguage(int lcid)** | void |  |
| **ApplyTheme(string colorPaletteUrl, string fontSchemeUrl, string backgroundImageUrl, bool shareGenerated)** | void |  |
| **ApplyWebTemplate(string webTemplate)** | void |  |
| **CreateAnonymousLink(ClientRuntimeContext context, string url, bool isEditLink)** | ClientResult<string> |  |
| **CreateAnonymousLinkWithExpiration(ClientRuntimeContext context, string url, bool isEditLink, string expirationString)** | ClientResult<string> |  |
| **CreateDefaultAssociatedGroups(string userLogin, string userLogin2, string groupNameSeed)** | void |  |
| **CreateOrganizationSharingLink(ClientRuntimeContext context, string url, bool isEditLink)** | ClientResult<string> |  |
| **CreateSitePage(string pageMetaData)** | ClientResult<string> |  |
| **DefaultDocumentLibrary()** | [List](#list-class) |  |
| **DefaultDocumentLibraryUrl(ClientRuntimeContext context, string webUrl)** | ClientResult<[DocumentLibraryInformation](#documentlibraryinformation-class)> |  |
| **DeleteAllAnonymousLinksForObject(ClientRuntimeContext context, string url)** | void |  |
| **DeleteAnonymousLinkForObject(ClientRuntimeContext context, string url, bool isEditLink, bool removeAssociatedSharingLinkGroup)** | void |  |
| **DeleteObject()** | void |  |
| **DestroyOrganizationSharingLink(ClientRuntimeContext context, string url, bool isEditLink, bool removeAssociatedSharingLinkGroup)** | void |  |
| **DoesPushNotificationSubscriberExist(Guid deviceAppInstanceId)** | ClientResult<bool> |  |
| **DoesUserHavePermissions([BasePermissions](#basepermissions-class) permissionMask)** | ClientResult<bool> |  |
| **EnsureTenantAppCatalog(string callerId)** | ClientResult<bool> |  |
| **EnsureUser(string logonName)** | [User](#user-class) |  |
| **EnsureUserByObjectId(Guid objectId, Guid tenantId, [PrincipalType](#principaltype-enum) principalType)** | [User](#user-class) |  |
| **ForwardObjectLink(ClientRuntimeContext context, string url, string peoplePickerInput, string emailSubject, string emailBody)** | [SharingResult](#sharingresult-class) |  |
| **GetAppBdcCatalog()** | [AppBdcCatalog](#appbdccatalog-class) |  |
| **GetAppBdcCatalogForAppInstance(Guid appInstanceId)** | [AppBdcCatalog](#appbdccatalog-class) |  |
| **GetAppInstanceById(Guid appInstanceId)** | [AppInstance](#appinstance-class) |  |
| **GetAppInstancesByProductId(Guid productId)** | ClientObjectList<[AppInstance](#appinstance-class)> |  |
| **GetAvailableWebTemplates(uint lcid, bool doIncludeCrossLanguage)** | [WebTemplateCollection](#webtemplatecollection-class) |  |
| **GetCatalog(int typeCatalog)** | [List](#list-class) |  |
| **GetChanges([ChangeQuery](#changequery-class) query)** | [ChangeCollection](#changecollection-class) |  |
| **GetDocumentAndMediaLibraries(ClientRuntimeContext context, string webFullUrl, bool includePageLibraries)** | IList<[DocumentLibraryInformation](#documentlibraryinformation-class)> |  |
| **GetDocumentLibraries(ClientRuntimeContext context, string webFullUrl)** | IList<[DocumentLibraryInformation](#documentlibraryinformation-class)> |  |
| **GetEntity(string namespace, string name)** | [Entity](#entity-class) |  |
| **GetFileByGuestUrl(string guestUrl)** | [File](#file-class) |  |
| **GetFileByGuestUrlEnsureAccess(string guestUrl, bool ensureAccess)** | [File](#file-class) |  |
| **GetFileById(Guid uniqueId)** | [File](#file-class) |  |
| **GetFileByLinkingUrl(string linkingUrl)** | [File](#file-class) |  |
| **GetFileByServerRelativePath([ResourcePath](#resourcepath-class) serverRelativePath)** | [File](#file-class) |  |
| **GetFileByServerRelativeUrl(string serverRelativeUrl)** | [File](#file-class) |  |
| **GetFileByStreamFrameUrl(string streamFrameUrl)** | [File](#file-class) |  |
| **GetFileByUrl(string fileUrl)** | [File](#file-class) |  |
| **GetFileByWOPIFrameUrl(string wopiFrameUrl)** | [File](#file-class) |  |
| **GetFolderById(Guid uniqueId)** | [Folder](#folder-class) |  |
| **GetFolderByServerRelativePath([ResourcePath](#resourcepath-class) serverRelativePath)** | [Folder](#folder-class) |  |
| **GetFolderByServerRelativeUrl(string serverRelativeUrl)** | [Folder](#folder-class) |  |
| **GetList(string strUrl)** | [List](#list-class) |  |
| **GetListByTitle(string title)** | [List](#list-class) |  |
| **GetListItem(string strUrl)** | [ListItem](#listitem-class) |  |
| **GetListItemByResourceId(string resourceId)** | [ListItem](#listitem-class) |  |
| **GetListItemUsingPath([ResourcePath](#resourcepath-class) path)** | [ListItem](#listitem-class) |  |
| **GetListOperation(Guid listId, Guid operationId)** | [SPLargeOperation](#splargeoperation-class) |  |
| **GetLists([GetListsParameters](#getlistsparameters-class) getListsParams)** | [ListCollection](#listcollection-class) |  |
| **GetListUsingPath([ResourcePath](#resourcepath-class) path)** | [List](#list-class) |  |
| **GetObjectSharingSettings(ClientRuntimeContext context, string objectUrl, int groupId, bool useSimplifiedRoles)** | [ObjectSharingSettings](#objectsharingsettings-class) |  |
| **GetPushNotificationSubscriber(Guid deviceAppInstanceId)** | [PushNotificationSubscriber](#pushnotificationsubscriber-class) |  |
| **GetPushNotificationSubscribersByArgs(string customArgs)** | [PushNotificationSubscriberCollection](#pushnotificationsubscribercollection-class) |  |
| **GetPushNotificationSubscribersByUser(string userName)** | [PushNotificationSubscriberCollection](#pushnotificationsubscribercollection-class) |  |
| **GetRecycleBinItems(string pagingInfo, int rowLimit, bool isAscending, [RecycleBinOrderBy](#recyclebinorderby-enum) orderBy, [RecycleBinItemState](#recyclebinitemstate-enum) itemState)** | [RecycleBinItemCollection](#recyclebinitemcollection-class) |  |
| **GetRecycleBinItemsByQueryInfo([RecycleBinQueryInformation](#recyclebinqueryinformation-class) queryInfo)** | [RecycleBinItemCollection](#recyclebinitemcollection-class) |  |
| **GetSharingLinkData(string linkUrl)** | ClientResult<[SharingLinkData](#sharinglinkdata-class)> |  |
| **GetSharingLinkKind(ClientRuntimeContext context, string fileUrl)** | ClientResult<[SharingLinkKind](#sharinglinkkind-enum)> |  |
| **GetSitePageCopyToStatus(Guid workItemId)** | ClientResult<string> |  |
| **GetSitePageMoveStatus(Guid workItemId)** | ClientResult<string> |  |
| **GetSiteUserIncludingDeletedByPuid(string puid)** | [User](#user-class) |  |
| **GetSPAppContextAsStream()** | ClientResult<Stream> |  |
| **GetStorageEntity(string key)** | [StorageEntity](#storageentity-class) |  |
| **GetSubwebsForCurrentUser([SubwebQuery](#subwebquery-class) query)** | [WebCollection](#webcollection-class) |  |
| **GetUserById(int userId)** | [User](#user-class) |  |
| **GetUserEffectivePermissions(string userName)** | ClientResult<[BasePermissions](#basepermissions-class)> |  |
| **GetViewFromPath([ResourcePath](#resourcepath-class) listPath)** | [View](#view-class) |  |
| **GetViewFromUrl(string listUrl)** | [View](#view-class) |  |
| **GetWebUrlFromPageUrl(ClientRuntimeContext context, string pageFullUrl)** | ClientResult<string> |  |
| **IncrementSiteClientTag()** | void |  |
| **LoadAndInstallApp(Stream appPackageStream)** | [AppInstance](#appinstance-class) |  |
| **LoadAndInstallAppInSpecifiedLocale(Stream appPackageStream, int installationLocaleLCID)** | [AppInstance](#appinstance-class) |  |
| **LoadApp(Stream appPackageStream, int installationLocaleLCID)** | [AppInstance](#appinstance-class) |  |
| **MapToIcon(string fileName, string progId, [IconSize](#iconsize-enum) size)** | ClientResult<string> |  |
| **PageContextCore()** | ClientResult<Stream> |  |
| **PageContextInfo(bool includeODBSettings, bool emitNavigationInfo)** | ClientResult<Stream> |  |
| **Recycle()** | void |  |
| **RegisterPushNotificationSubscriber(Guid deviceAppInstanceId, string serviceToken)** | [PushNotificationSubscriber](#pushnotificationsubscriber-class) |  |
| **RemoveStorageEntity(string key)** | void |  |
| **RemoveSupportedUILanguage(int lcid)** | void |  |
| **SetAccessRequestSiteDescriptionAndUpdate(string description)** | void |  |
| **SetStorageEntity(string key, string value, string description, string comments)** | void |  |
| **SetUseAccessRequestDefaultAndUpdate(bool useAccessRequestDefault)** | void |  |
| **ShareObject(ClientRuntimeContext context, string url, string peoplePickerInput, string roleValue, int groupId, bool propagateAcl, bool sendEmail, bool includeAnonymousLinkInEmail, string emailSubject, string emailBody, bool useSimplifiedRoles)** | [SharingResult](#sharingresult-class) |  |
| **UnregisterPushNotificationSubscriber(Guid deviceAppInstanceId)** | void |  |
| **UnshareObject(ClientRuntimeContext context, string url)** | [SharingResult](#sharingresult-class) |  |
| **Update()** | void |  |
| **WebUrlFromFolderUrlDirect([ClientContext](#clientcontext-class) context, Uri folderFullUrl)** | Uri |  |
| **WebUrlFromPageUrlDirect([ClientContext](#clientcontext-class) context, Uri pageFullUrl)** | Uri |  |
## WebCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[Web](#web-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [Web](#web-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **WebCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Add([WebCreationInformation](#webcreationinformation-class) parameters)** | [Web](#web-class) |  |
## WebCreationInformation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Description** | string |  |
| **Language** | int |  |
| **Title** | string |  |
| **Url** | string |  |
| **UseSamePermissionsAsParentSite** | bool |  |
| **WebTemplate** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## WebInformation Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Configuration** | short |  |
| **Created** | DateTime |  |
| **Description** | string |  |
| **Id** | Guid |  |
| **Language** | uint |  |
| **LastItemModifiedDate** | DateTime |  |
| **LastItemUserModifiedDate** | DateTime |  |
| **ServerRelativeUrl** | string |  |
| **Title** | string |  |
| **WebTemplate** | string |  |
| **WebTemplateId** | int |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **WebInformation(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## WebInformationPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Configuration** | string |  |
| **Created** | string |  |
| **Description** | string |  |
| **Id** | string |  |
| **Language** | string |  |
| **LastItemModifiedDate** | string |  |
| **LastItemUserModifiedDate** | string |  |
| **ServerRelativeUrl** | string |  |
| **Title** | string |  |
| **WebTemplate** | string |  |
| **WebTemplateId** | string |  |
## WebObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Alerts** | string |  |
| **AllProperties** | string |  |
| **AppTiles** | string |  |
| **AssociatedMemberGroup** | string |  |
| **AssociatedOwnerGroup** | string |  |
| **AssociatedVisitorGroup** | string |  |
| **Author** | string |  |
| **AvailableContentTypes** | string |  |
| **AvailableFields** | string |  |
| **CanModernizeHomepage** | string |  |
| **ContentTypes** | string |  |
| **CurrentUser** | string |  |
| **DataLeakagePreventionStatusInfo** | string |  |
| **DescriptionResource** | string |  |
| **EventReceivers** | string |  |
| **Features** | string |  |
| **Fields** | string |  |
| **Folders** | string |  |
| **HostedApps** | string |  |
| **Lists** | string |  |
| **ListTemplates** | string |  |
| **Navigation** | string |  |
| **ParentWeb** | string |  |
| **PushNotificationSubscribers** | string |  |
| **RecycleBin** | string |  |
| **RegionalSettings** | string |  |
| **RoleDefinitions** | string |  |
| **RootFolder** | string |  |
| **SiteCollectionAppCatalog** | string |  |
| **SiteGroups** | string |  |
| **SiteUserInfoList** | string |  |
| **SiteUsers** | string |  |
| **TenantAppCatalog** | string |  |
| **ThemeInfo** | string |  |
| **TitleResource** | string |  |
| **UserCustomActions** | string |  |
| **Webs** | string |  |
| **WorkflowAssociations** | string |  |
| **WorkflowTemplates** | string |  |
## WebPropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **AccessRequestListUrl** | string |  |
| **AccessRequestSiteDescription** | string |  |
| **Acronym** | string |  |
| **AllowAutomaticASPXPageIndexing** | string |  |
| **AllowCreateDeclarativeWorkflowForCurrentUser** | string |  |
| **AllowDesignerForCurrentUser** | string |  |
| **AllowMasterPageEditingForCurrentUser** | string |  |
| **AllowRevertFromTemplateForCurrentUser** | string |  |
| **AllowRssFeeds** | string |  |
| **AllowSaveDeclarativeWorkflowAsTemplateForCurrentUser** | string |  |
| **AllowSavePublishDeclarativeWorkflowForCurrentUser** | string |  |
| **AlternateCssUrl** | string |  |
| **AppInstanceId** | string |  |
| **ClassicWelcomePage** | string |  |
| **CommentsOnSitePagesDisabled** | string |  |
| **Configuration** | string |  |
| **ContainsConfidentialInfo** | string |  |
| **Created** | string |  |
| **CurrentChangeToken** | string |  |
| **CustomMasterUrl** | string |  |
| **CustomSiteActionsDisabled** | string |  |
| **Description** | string |  |
| **DescriptionForExistingLanguage** | string |  |
| **DescriptionTranslations** | string |  |
| **DesignerDownloadUrlForCurrentUser** | string |  |
| **DesignPackageId** | string |  |
| **DisableAppViews** | string |  |
| **DisableFlows** | string |  |
| **DisableRecommendedItems** | string |  |
| **DocumentLibraryCalloutOfficeWebAppPreviewersDisabled** | string |  |
| **EffectiveBasePermissions** | string |  |
| **EnableMinimalDownload** | string |  |
| **ExcludeFromOfflineClient** | string |  |
| **FontOptionForSiteFooterNav** | string |  |
| **FontOptionForSiteFooterTitle** | string |  |
| **FontOptionForSiteNav** | string |  |
| **FontOptionForSiteTitle** | string |  |
| **FooterAlignment** | string |  |
| **FooterBackgroundFocalPoint** | string |  |
| **FooterBlur** | string |  |
| **FooterColorIndexInDarkMode** | string |  |
| **FooterColorIndexInLightMode** | string |  |
| **FooterEmphasis** | string |  |
| **FooterEnabled** | string |  |
| **FooterLayout** | string |  |
| **FooterOverlayColor** | string |  |
| **FooterOverlayGradientDirection** | string |  |
| **FooterOverlayOpacity** | string |  |
| **HasFooterBackgroundImage** | string |  |
| **HasHeaderBackgroundImage** | string |  |
| **HasWebTemplateExtension** | string |  |
| **HeaderColorIndexInDarkMode** | string |  |
| **HeaderColorIndexInLightMode** | string |  |
| **HeaderEmphasis** | string |  |
| **HeaderLayout** | string |  |
| **HeaderOverlayColor** | string |  |
| **HeaderOverlayGradientDirection** | string |  |
| **HeaderOverlayOpacity** | string |  |
| **HideTitleInHeader** | string |  |
| **HorizontalQuickLaunch** | string |  |
| **Id** | string |  |
| **IsEduClass** | string |  |
| **IsEduClassProvisionChecked** | string |  |
| **IsEduClassProvisionPending** | string |  |
| **IsHomepageModernized** | string |  |
| **IsMultilingual** | string |  |
| **IsProvisioningComplete** | string |  |
| **IsRevertHomepageLinkHidden** | string |  |
| **Language** | string |  |
| **LastItemModifiedDate** | string |  |
| **LastItemUserModifiedDate** | string |  |
| **LogoAlignment** | string |  |
| **MasterUrl** | string |  |
| **MegaMenuEnabled** | string |  |
| **MembersCanShare** | string |  |
| **NavAudienceTargetingEnabled** | string |  |
| **NextStepsFirstRunEnabled** | string |  |
| **NoCrawl** | string |  |
| **NotificationsInOneDriveForBusinessEnabled** | string |  |
| **NotificationsInSharePointEnabled** | string |  |
| **ObjectCacheEnabled** | string |  |
| **OverwriteTranslationsOnChange** | string |  |
| **ResourcePath** | string |  |
| **PreviewFeaturesEnabled** | string |  |
| **PrimaryColor** | string |  |
| **QuickLaunchEnabled** | string |  |
| **RecycleBinEnabled** | string |  |
| **RelatedHubSiteIds** | string |  |
| **RequestAccessEmail** | string |  |
| **SaveSiteAsTemplateEnabled** | string |  |
| **SearchBoxInNavBar** | string |  |
| **SearchBoxPlaceholderText** | string |  |
| **SearchScope** | string |  |
| **ServerRelativePath** | string |  |
| **ServerRelativeUrl** | string |  |
| **ShouldExtendHeaderBgImageToNav** | string |  |
| **ShowUrlStructureForCurrentUser** | string |  |
| **SiteLogoDescription** | string |  |
| **SiteLogoUrl** | string |  |
| **SupportedUILanguageIds** | string |  |
| **SyndicationEnabled** | string |  |
| **TenantAdminMembersCanShare** | string |  |
| **TenantTagPolicyEnabled** | string |  |
| **ThemeApplicationActionHistory** | string |  |
| **ThemedCssFolderUrl** | string |  |
| **ThirdPartyMdmEnabled** | string |  |
| **Title** | string |  |
| **TitleForExistingLanguage** | string |  |
| **TitleTranslations** | string |  |
| **TreeViewEnabled** | string |  |
| **UIVersion** | string |  |
| **UIVersionConfigurationEnabled** | string |  |
| **Url** | string |  |
| **UseAccessRequestDefault** | string |  |
| **WebTemplate** | string |  |
| **WebTemplateConfiguration** | string |  |
| **WebTemplatesGalleryFirstRunEnabled** | string |  |
| **WelcomePage** | string |  |
## WebProxy Class

Namespace: Microsoft.SharePoint.Client



### Methods

| Name | Returns | Summary |
|---|---|---|
| **Invoke(ClientRuntimeContext context, [WebRequestInfo](#webrequestinfo-class) requestInfo)** | ClientResult<[WebResponseInfo](#webresponseinfo-class)> |  |
## WebRequestInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Body** | string |  |
| **Headers** | IDictionary<string, string> |  |
| **Method** | string |  |
| **Url** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## WebResponseInfo Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Body** | string |  |
| **Headers** | IDictionary<string, string> |  |
| **StatusCode** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## WebTemplate Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Description** | string |  |
| **DisplayCategory** | string |  |
| **Id** | int |  |
| **ImageUrl** | string |  |
| **IsHidden** | bool |  |
| **IsRootWebOnly** | bool |  |
| **IsSubWebOnly** | bool |  |
| **Lcid** | uint |  |
| **Name** | string |  |
| **Title** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **WebTemplate(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## WebTemplateCollection Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientObjectCollection<[WebTemplate](#webtemplate-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [WebTemplate](#webtemplate-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **WebTemplateCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetByName(string name)** | [WebTemplate](#webtemplate-class) |  |
## WebTemplatePropertyNames Class

Namespace: Microsoft.SharePoint.Client



### Fields

| Name | Type | Summary |
|---|---|---|
| **Description** | string |  |
| **DisplayCategory** | string |  |
| **Id** | string |  |
| **ImageUrl** | string |  |
| **IsHidden** | string |  |
| **IsRootWebOnly** | string |  |
| **IsSubWebOnly** | string |  |
| **Lcid** | string |  |
| **Name** | string |  |
| **Title** | string |  |
## WorkflowConfigurationCreateRequest Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Approvers** | string[] |  |
| **CategoryID** | string |  |
| **Country** | string |  |
| **ESignNeeded** | bool |  |
| **Language** | string |  |
| **Reviewers** | string[] |  |
| **Source** | string |  |
| **Type** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## WorkflowConfigurationEditRequest Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Approvers** | string[] |  |
| **ConfigurationID** | int |  |
| **ESignNeeded** | bool |  |
| **Reviewers** | string[] |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## WorkflowConfigurationResponse Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Approvers** | IEnumerable<[ConfiguredUserInfo](#configureduserinfo-class)> |  |
| **CategoryID** | string |  |
| **CategoryName** | string |  |
| **ConfigurationID** | int |  |
| **Country** | string |  |
| **ESignNeeded** | bool |  |
| **Language** | string |  |
| **Reviewers** | IEnumerable<[ConfiguredUserInfo](#configureduserinfo-class)> |  |
| **Source** | string |  |
| **Type** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## WorkflowConfigurationSearchFilters Class

Namespace: Microsoft.SharePoint.Client

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CategoryID** | string |  |
| **Country** | string |  |
| **Language** | string |  |
| **Source** | string |  |
| **Type** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FeatureScope Enum

Namespace: Microsoft.SharePoint.Client.Administration



### Values

| Name | Summary |
|---|---|
| **Site** |  |
| **Web** |  |
## MnAGroupConnectedPreValidationCheckResult Enum

Namespace: Microsoft.SharePoint.Client.Administration



### Values

| Name | Summary |
|---|---|
| **CheckDisabled** |  |
| **Success** |  |
| **IdmEntryDoesNotExist** |  |
| **IdmTooManyEntries** |  |
| **IdmEntryDoesNotCorrespondWithRequest** |  |
## MnALicenseType Enum

Namespace: Microsoft.SharePoint.Client.Administration



### Values

| Name | Summary |
|---|---|
| **MnAODMove** |  |
| **MnASiteMove** |  |
## MnAStatusCode Enum

Namespace: Microsoft.SharePoint.Client.Administration



### Values

| Name | Summary |
|---|---|
| **Success** |  |
| **FeatureIsNotEnabled** |  |
| **MnAMonetizationIsNotEnabled** |  |
| **MnAWrongPartnerMySiteHostIdentification** |  |
| **MnATrustNoSetupForPartner** |  |
| **MnAReverseTrustNeedsRequiredPartnerRole** |  |
| **MnATrustWrongCmdletUsage** |  |
| **MnATrustNoSetupForPartnerInRole** |  |
| **MnATrustNotEstablishedByPartner** |  |
| **MnATrustDormant** |  |
| **MnATrustDormantByPartner** |  |
| **MnATrustCouldNotContactPartner** |  |
| **MnATrustGoodToProceed** |  |
| **MnAOdbFailedToGetUrlForSourceUPN** |  |
| **MnAOdbForSourceUPNDoesNotExist** |  |
| **MnAOdbForSourceUPNDoesNotExistYet** |  |
| **MnAIdentityMapEntryDoesNotExistsForSourceUPN** |  |
| **MnAIdentityMapEntryTooManyForSourceUPN** |  |
| **MnAIdentityMapEntryDoesNotMatchRequest** |  |
| **MnAOdbUsersAreNotLicensed** |  |
| **MnATargetUpnIsInvalid** |  |
| **MnATargetDomainIsAlreadyInSourceSiteUsers** |  |
| **MnATargetUserDoesNotExist** |  |
| **MnATargetUserIsNotSpoEnabled** |  |
| **MnAUGroupThrownToGetPathForTarget** |  |
| **MnAUGroupFailedToGetPathForTarget** |  |
| **MnAUGroupFailedToGetUrlForSourceAlias** |  |
| **MnAUGroupForSourceAliasDoesNotExist** |  |
| **MnAUGroupIdentityMapEntryDoesNotExistForSourceGroup** |  |
| **MnAUGroupIdentityMapEntryTooManyForSourceGroup** |  |
| **MnAUGroupIdentityMapGroupEntryDoesNotMatchRequest** |  |
| **MnAUGroupIdDoesNotMatchGroupAlias** |  |
| **MnAMigrationToSubsiteLevel** |  |
| **MnAContentPathCorrectnessCheckError** |  |
| **MnASourceSiteDoesNotExist** |  |
| **MnADomainNameIsInCorrect** |  |
| **MnABlockedRootSite** |  |
| **MnABlockedContentHubSite** |  |
| **MnASourceSiteArchived** |  |
| **MnASourceSitePreValidationsFailed** |  |
| **MnASourceSiteUnlicensedOdb** |  |
| **MnAMoveJobWasNotCreated** |  |
| **MnAMoveJobCreationFailed** |  |
| **MnATargetMySiteHostQuotaAdjustmentNeeded** |  |
| **MnASiteMoveTargetUrlHasWriteConflict** |  |
| **MnAOdbOwnerUrlMismatch** |  |
| **MnATargetUrlNotValidForRename** |  |
| **MnAFatalErrorAdminSiteCouldNotBeUsedAsMySiteHost** |  |
| **MnABYOKEnabledOnSourceTenant** |  |
| **MnAPartnersOnTheSameFarm** |  |
| **MnATargetSideEnvironmentHasConditionsThatBlockTheMove** |  |
| **MnASiteMoveIsInprogressOrFinished** |  |
| **MnAPartnersFarmsAreIncompatible** |  |
| **MnAMoveJobNotFoundByMoveJobKey** |  |
| **MnAMoveJobStateRequestFailed** |  |
| **MnAOdbMoveJobNotFoundBySourceUpn** |  |
| **MnATapsMoveReportRequest** |  |
| **MnAMoveJobStopRequestFailed** |  |
| **MnAMoveJobStopFailedBecauseJobInProgress** |  |
## MnATenantIdentityMapCallCorrectnessCheckResult Enum

Namespace: Microsoft.SharePoint.Client.Administration



### Values

| Name | Summary |
|---|---|
| **TrustIsNotEstablishedYet** |  |
| **CallFromTheSourceSide** |  |
| **CallFromTheTargetSide** |  |
| **CallUnderReverseConfig** |  |
## MnAUserLicenseCheckResult Enum

Namespace: Microsoft.SharePoint.Client.Administration



### Values

| Name | Summary |
|---|---|
| **Success** |  |
| **IdmEntryDoesNotExist** |  |
| **IdmTooManyEntries** |  |
| **IdmEntryDoesNotCorrespondWithRequest** |  |
| **TargetUserIsNotLicensed** |  |
| **SourceUserIsNotLicensed** |  |
| **TargetUserDoesNotExists** |  |
| **TargetUserIsNotSpoEnabled** |  |
## MnAWorkManagerContentType Enum

Namespace: Microsoft.SharePoint.Client.Administration



### Values

| Name | Summary |
|---|---|
| **Odb** |  |
| **Group** |  |
| **RegSite** |  |
## OrgRelationRole Enum

Namespace: Microsoft.SharePoint.Client.Administration



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Source** |  |
| **Target** |  |
## OrgRelationScenario Enum

Namespace: Microsoft.SharePoint.Client.Administration



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **MnA** |  |
## OrgRelationState Enum

Namespace: Microsoft.SharePoint.Client.Administration



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **MergeContentDefined** |  |
| **IdentityMappingInProgress** |  |
| **IdentityMappingCompleted** |  |
| **ContentMergeInProgress** |  |
| **ContentMergeCompleted** |  |
## OrgRelationVerificationStatus Enum

Namespace: Microsoft.SharePoint.Client.Administration



### Values

| Name | Summary |
|---|---|
| **NotEstablished** |  |
| **NotEstablishedByPartner** |  |
| **Dormant** |  |
| **DormantByPartner** |  |
| **GoodToProceed** |  |
| **CouldNotContactPartner** |  |
## PartnerCompanyIdLookupStatus Enum

Namespace: Microsoft.SharePoint.Client.Administration



### Values

| Name | Summary |
|---|---|
| **Ok** |  |
| **NotEstablishedByPartner** |  |
| **NotAuthorized** |  |
| **InvalidRequest** |  |
| **CouldNotContactPartner** |  |
## SPBlockDownloadFileTypeId Enum

Namespace: Microsoft.SharePoint.Client.Administration



### Values

| Name | Summary |
|---|---|
| **TeamsMeetingRecording** |  |
## TenantIdentityMapItemType Enum

Namespace: Microsoft.SharePoint.Client.Administration



### Values

| Name | Summary |
|---|---|
| **User** |  |
| **Group** |  |
## TenantIdentityMappingGroupField Enum

Namespace: Microsoft.SharePoint.Client.Administration



### Values

| Name | Summary |
|---|---|
| **SourceGroupObjectId** |  |
| **TargetGroupObjectId** |  |
| **TargetGroupName** |  |
## TenantIdentityMappingGroupType Enum

Namespace: Microsoft.SharePoint.Client.Administration



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **RegularGroup** |  |
| **AdminGroup** |  |
| **O365Group** |  |
## TenantIdentityMappingUserField Enum

Namespace: Microsoft.SharePoint.Client.Administration



### Values

| Name | Summary |
|---|---|
| **SourceUserKey** |  |
| **TargetUserPuid** |  |
| **TargetUserUpn** |  |
| **TargetUserEmail** |  |
## TenantIdentityMappingUserType Enum

Namespace: Microsoft.SharePoint.Client.Administration



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **RegularUser** |  |
| **AdminUser** |  |
| **GuestUser** |  |
## TenantIdentityMigrationState Enum

Namespace: Microsoft.SharePoint.Client.Administration



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **ReadyForMigration** |  |
| **MigrationInProgress** |  |
| **MigrationCompleted** |  |
| **MigrationSuspended** |  |
## TenantIdentityMigrationStatus Enum

Namespace: Microsoft.SharePoint.Client.Administration



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Succeeded** |  |
| **UnexceptedFailure** |  |
| **MigratorInternalFailure** |  |
| **UserMigrationSucceeded_GroupMigrationSucceeded** |  |
| **UserMigrationSucceeded_GroupMigrationInternalFailure** |  |
| **UserMigrationInternalFailure_GroupMigrationSucceeded** |  |
| **UserMigrationInternalFailure_GroupMigrationInternalFailure** |  |
## TenantStoreIdentityMigrationProperty Enum

Namespace: Microsoft.SharePoint.Client.Administration



### Values

| Name | Summary |
|---|---|
| **IdentityMigrationState** |  |
| **IdentityMigrationStatus** |  |
| **IdentityMigrationStatusLastUpdated** |  |
## AnalyticsUsageEntry Class

Namespace: Microsoft.SharePoint.Client.Analytics

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **AnalyticsUsageEntry(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **LogAnalyticsAppEvent(ClientRuntimeContext context, Guid appEventTypeId, string itemId)** | void |  |
| **LogAnalyticsAppEvent2(ClientRuntimeContext context, Guid appEventTypeId, string itemId, Guid rollupScopeId, Guid siteId, string userId)** | void |  |
| **LogAnalyticsEvent(ClientRuntimeContext context, int eventTypeId, string itemId)** | void |  |
| **LogAnalyticsEvent2(ClientRuntimeContext context, int eventTypeId, string itemId, Guid rollupScopeId, Guid siteId, string userId)** | void |  |
## EventTypeId Enum

Namespace: Microsoft.SharePoint.Client.Analytics



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **First** |  |
| **View** |  |
| **RecommendationView** |  |
| **RecommendationClick** |  |
| **Last** |  |
## AccessTokenOptionalClaim Class

Namespace: Microsoft.SharePoint.Client.OAuth

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Acrs** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **AccessTokenOptionalClaim(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## AccessTokenOptionalClaimPropertyNames Class

Namespace: Microsoft.SharePoint.Client.OAuth



### Fields

| Name | Type | Summary |
|---|---|---|
| **Acrs** | string |  |
## NativeClient Class

Namespace: Microsoft.SharePoint.Client.OAuth

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **NativeClient(ClientRuntimeContext context)** |  |
| **NativeClient(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Authenticate()** | void |  |
## ClickManager Class

Namespace: Microsoft.SharePoint.Client.PageInstrumentation



### Methods

| Name | Returns | Summary |
|---|---|---|
| **RecordClick(ClientRuntimeContext context, string pageCorrelationId, string clickType, string clickData, DateTime clickUTCTime)** | void |  |
## PageImpressionClient Class

Namespace: Microsoft.SharePoint.Client.PageInstrumentation

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **BasePageCorrelationId** | string |  |
| **ClientIdToClickInfoMap** | IDictionary<string, string> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TargetedSiteFlags Enum

Namespace: Microsoft.SharePoint.Client.PortalAndOrgNews



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **IsVivaBackend** |  |
| **IsVivaHomeOptedOut** |  |
| **IsInDraftMode** |  |
| **IsTargetedForFrontlineWorker** |  |
| **IsTargetedForInformationWorker** |  |
| **IsGoBackToConnectionsButtonDisabled** |  |
## EngageDistributionInfo Class

Namespace: Microsoft.SharePoint.Client.Publishing

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AssetsFolderName** | string |  |
| **DestinationId** | string |  |
| **DistributedDate** | DateTime |  |
| **OwnerId** | string |  |
| **RawThreadId** | string |  |
| **ThreadId** | string |  |
| **ThreadStarterId** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## BlockDownloadLinksFileType Enum

Namespace: Microsoft.SharePoint.Client.Sharing



### Values

| Name | Summary |
|---|---|
| **WebPreviewableFiles** |  |
| **ServerRenderedFilesOnly** |  |
## DocumentSharingManager Class

Namespace: Microsoft.SharePoint.Client.Sharing



### Methods

| Name | Returns | Summary |
|---|---|---|
| **CanMemberShare(ClientRuntimeContext context, [List](#list-class) list)** | ClientResult<bool> |  |
| **GetRoleDefinition(ClientRuntimeContext context, [Role](#role-enum) role)** | [RoleDefinition](#roledefinition-class) |  |
| **IsDocumentSharingEnabled(ClientRuntimeContext context, [List](#list-class) list)** | ClientResult<bool> |  |
| **RemoveItemsFromSharedWithMeView(ClientRuntimeContext context, IList<string> itemUrls)** | IEnumerable<[SharedWithMeViewItemRemovalResult](#sharedwithmeviewitemremovalresult-class)> |  |
| **RemoveItemsFromSharedWithMeViewByPath(ClientRuntimeContext context, IList<[ResourcePath](#resourcepath-class)> itemPaths)** | IEnumerable<[SharedWithMeViewItemRemovalResult](#sharedwithmeviewitemremovalresult-class)> |  |
| **UpdateDocumentSharingInfo(ClientRuntimeContext context, string resourceAddress, IList<[UserRoleAssignment](#userroleassignment-class)> userRoleAssignments, bool validateExistingPermissions, bool additiveMode, bool sendServerManagedNotification, string customMessage, bool includeAnonymousLinksInNotification, bool propagateAcl)** | IList<[UserSharingResult](#usersharingresult-class)> |  |
## MainLinkAudience Enum

Namespace: Microsoft.SharePoint.Client.Sharing



### Values

| Name | Summary |
|---|---|
| **OnlyPeopleAdded** |  |
| **Organization** |  |
| **Anyone** |  |
## RemoveItemsFromSharedWithMeViewErrorCode Enum

Namespace: Microsoft.SharePoint.Client.Sharing



### Values

| Name | Summary |
|---|---|
| **Success** |  |
| **UnableToRemoveItem** |  |
| **InvalidItemSharing** |  |
| **InvalidListItem** |  |
## Role Enum

Namespace: Microsoft.SharePoint.Client.Sharing



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **View** |  |
| **Edit** |  |
| **Owner** |  |
| **LimitedView** |  |
| **LimitedEdit** |  |
| **Review** |  |
| **RestrictedView** |  |
| **Submit** |  |
| **ManageList** |  |
## SharedObjectType Enum

Namespace: Microsoft.SharePoint.Client.Sharing



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **File** |  |
| **Folder** |  |
| **Item** |  |
| **List** |  |
| **Web** |  |
| **Max** |  |
## SharedWithMeViewItemRemovalResult Class

Namespace: Microsoft.SharePoint.Client.Sharing

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ErrorCode** | [RemoveItemsFromSharedWithMeViewErrorCode](#removeitemsfromsharedwithmeviewerrorcode-enum) |  |
| **ErrorMessage** | string |  |
| **Success** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SharingDomainRestrictionMode Enum

Namespace: Microsoft.SharePoint.Client.Sharing



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **AllowList** |  |
| **BlockList** |  |
## SharingEntityResultReason Enum

Namespace: Microsoft.SharePoint.Client.Sharing



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Success** |  |
| **Resolved** |  |
| **ResolveEntityFailed** |  |
| **ExternalInviteeNotAllowed** |  |
| **ExistingExternalUserNotAllowedOrgLink** |  |
| **SharingToBlockedUserOnODB** |  |
| **EntityCouldNotBeResolved** |  |
| **AccountDisabled** |  |
| **SharingToBlockedDomain** |  |
| **SharingToUnresolvedEntity** |  |
| **SharingSettingPolicy** |  |
| **SharingToInvalidEmail** |  |
| **ExternalSharingNotSupportedforLoop** |  |
| **ClaimNotAllowed** |  |
| **ClientPeoplePickerEmailBlockedForODBByAdmin** |  |
| **ResolvedButNoShareResult_CheckRecipientState** |  |
| **ExternalSharingNotSupportedforAMSRCTToken** |  |
| **SharingToGuestUserNotCurrentlyOnSharedChannelNotAllowed** |  |
| **InvitationBlockedByAADB2BCollaborationSettings** |  |
| **SharingToBlockedBySiteRAC** |  |
| **SharingBlockedByCircleOfWork** |  |
## SharingLinkExpressOptions Enum

Namespace: Microsoft.SharePoint.Client.Sharing



### Values

| Name | Summary |
|---|---|
| **AddressBarLink** |  |
## SharingScope Enum

Namespace: Microsoft.SharePoint.Client.Sharing



### Values

| Name | Summary |
|---|---|
| **Anyone** |  |
| **Organization** |  |
| **SpecificPeople** |  |
| **Uninitialized** |  |
## SharingSettingPolicyType Enum

Namespace: Microsoft.SharePoint.Client.Sharing



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **GeneralPolicy** |  |
| **CollaborationType** |  |
| **TenantDoesNotAllowExternalSharing** |  |
| **TenantOnlyAllowsExistingUserSharing** |  |
| **TenantOnlyAllowsAuthUserSharing** |  |
| **SiteDoesNotAllowExternalSharing** |  |
| **SiteOnlyAllowsExistingUserSharing** |  |
| **SiteOnlyAllowsAuthUserSharing** |  |
| **AllMySitesDoesNotAllowExternalSharing** |  |
| **AllMySitesOnlyAllowsExistingUserSharing** |  |
| **AllMySitesOnlyAllowsAuthUserSharing** |  |
| **FluidComponentsNotAllowedExternalSharing** |  |
| **RCTAMSCallerDoesNotAllowSharing** |  |
| **TenantFolderAnonymousLinkPermission** |  |
| **TenantFileAnonymousLinkPermission** |  |
| **SharerNotInWhoCanShareGroup** |  |
| **SharerNotInGuestSharingGroup** |  |
| **ShareeNotInWhoCanBeSharedWithList** |  |
| **TenantSPListAnonymousLinkPermission** |  |
| **AgentNotPermittedToShareExternally** |  |
| **TenantLevelNotInAllowDomainList** |  |
| **TenantLevelInDenyDomainList** |  |
| **SiteLevelNotInAllowDomainList** |  |
| **SiteLevelInDenyDomainList** |  |
| **AADB2BLevelInvitationDomainBlocked** |  |
| **AADB2BLevelGuestInviteBlocked** |  |
| **DLPPolicy** |  |
| **InformationBarrierPolicy** |  |
| **SiteInformationBarrier** |  |
| **TenantInformationBarrier** |  |
| **UserInformationBarrier** |  |
| **SiteIBImplicitMode** |  |
| **SiteIBOwnerModeratedMode** |  |
| **SiteIBModeNotOpen** |  |
| **InformationBarrierDiscoverable** |  |
| **ExclusionList** |  |
| **SubmitOnlyLinksSupportedOnFolderOnly** |  |
| **SubmitOnlyLinksDisabled** |  |
| **UnresolvedAndInternalByVerifiedDomainName** |  |
| **AnonymousLinksBlockedByChannelCapabilities** |  |
| **TeamsChannelRosterCapabilities** |  |
## SharingVariant Enum

Namespace: Microsoft.SharePoint.Client.Sharing



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **AddressBarLink** |  |
| **PasswordProtected** |  |
| **TrackLinkUsers** |  |
| **Embeddable** |  |
| **Ephemeral** |  |
| **RestrictToExistingRelationships** |  |
| **MainLink** |  |
| **NonDurableRedeem** |  |
## UserRoleAssignment Class

Namespace: Microsoft.SharePoint.Client.Sharing

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Role** | [Role](#role-enum) |  |
| **UserId** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## UserSharingResult Class

Namespace: Microsoft.SharePoint.Client.Sharing

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AllowedRoles** | IEnumerable<[Role](#role-enum)> |  |
| **CurrentRole** | [Role](#role-enum) |  |
| **DisplayName** | string |  |
| **Email** | string |  |
| **ExpirationDateTimeOnACE** | DateTime |  |
| **InvitationLink** | string |  |
| **IsUserKnown** | bool |  |
| **Message** | string |  |
| **OtherMails** | string |  |
| **Status** | bool |  |
| **User** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## WebSharingManager Class

Namespace: Microsoft.SharePoint.Client.Sharing



### Methods

| Name | Returns | Summary |
|---|---|---|
| **CanMemberShare(ClientRuntimeContext context, [Web](#web-class) web)** | ClientResult<bool> |  |
| **UpdateWebSharingInformation(ClientRuntimeContext context, [Web](#web-class) web, IList<[UserRoleAssignment](#userroleassignment-class)> userRoleAssignments, bool sendServerManagedNotification, string customMessage, bool additivePermission, bool allowExternalSharing)** | IList<[UserSharingResult](#usersharingresult-class)> |  |
## SiteHealthResult Class

Namespace: Microsoft.SharePoint.Client.SiteHealth

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **MessageAsText** | string |  |
| **RuleHelpLink** | string |  |
| **RuleId** | Guid |  |
| **RuleIsRepairable** | bool |  |
| **RuleName** | string |  |
| **Status** | [SiteHealthStatusType](#sitehealthstatustype-enum) |  |
| **TimeStamp** | DateTime |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SiteHealthStatusType Enum

Namespace: Microsoft.SharePoint.Client.SiteHealth



### Values

| Name | Summary |
|---|---|
| **Passed** |  |
| **FailedWarning** |  |
| **FailedError** |  |
## SiteHealthSummary Class

Namespace: Microsoft.SharePoint.Client.SiteHealth

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FailedErrorCount** | int |  |
| **FailedWarningCount** | int |  |
| **PassedCount** | int |  |
| **Results** | IList<[SiteHealthResult](#sitehealthresult-class)> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **SiteHealthSummary(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SiteHealthSummaryPropertyNames Class

Namespace: Microsoft.SharePoint.Client.SiteHealth



### Fields

| Name | Type | Summary |
|---|---|---|
| **FailedErrorCount** | string |  |
| **FailedWarningCount** | string |  |
| **PassedCount** | string |  |
| **Results** | string |  |
## ArchiveStatusType Enum

Namespace: Microsoft.SharePoint.Client.Utilities



### Values

| Name | Summary |
|---|---|
| **NotArchived** |  |
| **FullyArchived** |  |
| **RecentlyArchived** |  |
| **Reactivating** |  |
## AutofillColumnInfo Class

Namespace: Microsoft.SharePoint.Client.Utilities

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ColumnDataType** | string |  |
| **columnName** | string |  |
| **isEnabled** | bool |  |
| **overwriteMode** | int |  |
| **processingPass** | uint |  |
| **prompt** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## DateTimeFormat Enum

Namespace: Microsoft.SharePoint.Client.Utilities



### Values

| Name | Summary |
|---|---|
| **DateTime** |  |
| **DateOnly** |  |
| **TimeOnly** |  |
| **ISO8601** |  |
| **MonthDayOnly** |  |
| **MonthYearOnly** |  |
| **LongDate** |  |
| **UnknownFormat** |  |
## EmailProperties Class

Namespace: Microsoft.SharePoint.Client.Utilities

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AdditionalHeaders** | IDictionary<string, string> |  |
| **BCC** | IEnumerable<string> |  |
| **Body** | string |  |
| **CC** | IEnumerable<string> |  |
| **From** | string |  |
| **Subject** | string |  |
| **To** | IEnumerable<string> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FileHandlerWopiProperties Class

Namespace: Microsoft.SharePoint.Client.Utilities

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FileGetUrl** | string |  |
| **FileId** | string |  |
| **FilePutUrl** | string |  |
| **ResourceId** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FileHandlerWopiProperties(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## FileHandlerWopiPropertiesPropertyNames Class

Namespace: Microsoft.SharePoint.Client.Utilities



### Fields

| Name | Type | Summary |
|---|---|---|
| **FileGetUrl** | string |  |
| **FileId** | string |  |
| **FilePutUrl** | string |  |
| **ResourceId** | string |  |
## IconSize Enum

Namespace: Microsoft.SharePoint.Client.Utilities



### Values

| Name | Summary |
|---|---|
| **Size16** |  |
| **Size32** |  |
| **Size256** |  |
## JsonTheme Class

Namespace: Microsoft.SharePoint.Client.Utilities

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **name** | string |  |
| **themeJson** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## KnowledgeAgentScopeMode Enum

Namespace: Microsoft.SharePoint.Client.Utilities



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **InclusionList** |  |
| **ExclusionList** |  |
## LLMColumnInfo Class

Namespace: Microsoft.SharePoint.Client.Utilities

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AutofillColumnType** | string |  |
| **IsEnabled** | bool |  |
| **OverwriteMode** | int |  |
| **ProcessingPass** | uint |  |
| **Prompt** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## LogAppErrorResult Enum

Namespace: Microsoft.SharePoint.Client.Utilities



### Values

| Name | Summary |
|---|---|
| **Success** |  |
| **AccessDenied** |  |
| **ErrorsThrottled** |  |
## PolicyLicenseUtilities Class

Namespace: Microsoft.SharePoint.Client.Utilities

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **PolicyLicenseUtilities(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **CheckTenantM365CopilotBusinessChatLicense(ClientRuntimeContext context, string clientType)** | ClientResult<bool> |  |
## PrincipalInfo Class

Namespace: Microsoft.SharePoint.Client.Utilities

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Department** | string |  |
| **DisplayName** | string |  |
| **Email** | string |  |
| **JobTitle** | string |  |
| **LoginName** | string |  |
| **Mobile** | string |  |
| **PrincipalId** | int |  |
| **PrincipalType** | [PrincipalType](#principaltype-enum) |  |
| **SIPAddress** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## PrincipalSource Enum

Namespace: Microsoft.SharePoint.Client.Utilities



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **UserInfoList** |  |
| **Windows** |  |
| **MembershipProvider** |  |
| **RoleProvider** |  |
| **All** |  |
## PrincipalType Enum

Namespace: Microsoft.SharePoint.Client.Utilities



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **User** |  |
| **DistributionList** |  |
| **SecurityGroup** |  |
| **SharePointGroup** |  |
| **ConsumerGroup** |  |
| **All** |  |
| **AppConsentPrincipal** |  |
| **ReservedForFutureUse** |  |
## SmartWikiEntryScopeValue Enum

Namespace: Microsoft.SharePoint.Client.Utilities



### Values

| Name | Summary |
|---|---|
| **NoSites** |  |
| **AllSites** |  |
| **ExcludeSelectedSites** |  |
| **IncludeSelectedSites** |  |
## SPSocialSwitch Class

Namespace: Microsoft.SharePoint.Client.Utilities



### Methods

| Name | Returns | Summary |
|---|---|---|
| **IsFollowingFeatureEnabled(ClientRuntimeContext context)** | ClientResult<bool> |  |
## SPWOPIFrameAction Enum

Namespace: Microsoft.SharePoint.Client.Utilities



### Values

| Name | Summary |
|---|---|
| **View** |  |
| **Edit** |  |
| **MobileView** |  |
| **InteractivePreview** |  |
| **Syndicate** |  |
| **LegacyWebService** |  |
## SyntexSiteScopeContentCenterMode Enum

Namespace: Microsoft.SharePoint.Client.Utilities



### Values

| Name | Summary |
|---|---|
| **Unset** |  |
| **Enabled** |  |
| **Disabled** |  |
## ThemingOptions Class

Namespace: Microsoft.SharePoint.Client.Utilities

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **hideDefaultThemes** | bool |  |
| **themePreviews** | [JsonTheme](#jsontheme-class)[] |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## UploadStatus Class

Namespace: Microsoft.SharePoint.Client.Utilities

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ExpectedContentRange** | string |  |
| **ExpirationDateTime** | DateTime |  |
| **UploadId** | Guid |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **UploadStatus(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## UploadStatusPropertyNames Class

Namespace: Microsoft.SharePoint.Client.Utilities



### Fields

| Name | Type | Summary |
|---|---|---|
| **ExpectedContentRange** | string |  |
| **ExpirationDateTime** | string |  |
| **UploadId** | string |  |
## Utility Class

Namespace: Microsoft.SharePoint.Client.Utilities



### Methods

| Name | Returns | Summary |
|---|---|---|
| **ContentCenterExperienceEnabled(ClientRuntimeContext context, [Web](#web-class) web, bool useCachedValues)** | ClientResult<bool> |  |
| **CreateEmailBodyForInvitation(ClientRuntimeContext context, string pageAddress)** | ClientResult<string> |  |
| **CreateNewDiscussion(ClientRuntimeContext context, [List](#list-class) list, string title)** | [ListItem](#listitem-class) |  |
| **CreateNewDiscussionReply(ClientRuntimeContext context, [ListItem](#listitem-class) parent)** | [ListItem](#listitem-class) |  |
| **CreateWikiPageInContextWeb(ClientRuntimeContext context, [WikiPageCreationInformation](#wikipagecreationinformation-class) parameters)** | [File](#file-class) |  |
| **FormatDateTime(ClientRuntimeContext context, [Web](#web-class) web, DateTime datetime, [DateTimeFormat](#datetimeformat-enum) format)** | ClientResult<string> |  |
| **GetAppLicenseDeploymentId(ClientRuntimeContext context)** | ClientResult<Guid> |  |
| **GetAppLicenseInformation(ClientRuntimeContext context, Guid productId)** | ClientResult<[AppLicenseCollection](#applicensecollection-class)> |  |
| **GetCurrentUserEmailAddresses(ClientRuntimeContext context)** | ClientResult<string> |  |
| **GetLocalizedString(ClientRuntimeContext context, string source, string defaultResourceFile, int language)** | ClientResult<string> |  |
| **GetLowerCaseString(ClientRuntimeContext context, string sourceValue, int lcid)** | ClientResult<string> |  |
| **GetPeoplePickerURL(ClientRuntimeContext context, [Web](#web-class) web, [FieldUser](#fielduser-class) fieldUser)** | ClientResult<string> |  |
| **GetUserPermissionLevels(ClientRuntimeContext context)** | IList<string> |  |
| **ImportAppLicense(ClientRuntimeContext context, string licenseTokenToImport, string contentMarket, string billingMarket, string appName, string iconUrl, string providerName, int appSubtype)** | void |  |
| **IsEmailServerSet(ClientRuntimeContext context, [Web](#web-class) web)** | ClientResult<bool> |  |
| **IsUserLicensedForEntityInContext(ClientRuntimeContext context, string licensableEntity)** | ClientResult<bool> |  |
| **LocalizeWebPartGallery(ClientRuntimeContext context, [ListItemCollection](#listitemcollection-class) items)** | ClientObjectList<[ListItem](#listitem-class)> |  |
| **LogCustomAppError(ClientRuntimeContext context, string error)** | ClientResult<[LogAppErrorResult](#logapperrorresult-enum)> |  |
| **LogCustomRemoteAppError(ClientRuntimeContext context, Guid productId, string error)** | ClientResult<[LogAppErrorResult](#logapperrorresult-enum)> |  |
| **MarkDiscussionAsFeatured(ClientRuntimeContext context, string listID, string topicIDs)** | void |  |
| **ResolvePrincipal(ClientRuntimeContext context, [Web](#web-class) web, string input, [PrincipalType](#principaltype-enum) scopes, [PrincipalSource](#principalsource-enum) sources, [UserCollection](#usercollection-class) usersContainer, bool inputIsEmailOnly)** | ClientResult<[PrincipalInfo](#principalinfo-class)> |  |
| **SearchPrincipals(ClientRuntimeContext context, [Web](#web-class) web, string input, [PrincipalType](#principaltype-enum) scopes, [PrincipalSource](#principalsource-enum) sources, [UserCollection](#usercollection-class) usersContainer, int maxCount)** | IList<[PrincipalInfo](#principalinfo-class)> |  |
| **SendEmail(ClientRuntimeContext context, [EmailProperties](#emailproperties-class) properties)** | void |  |
| **TenantHasSyntexLicenseV1(ClientRuntimeContext context, [Web](#web-class) web, bool useCachedValues)** | ClientResult<bool> |  |
| **UnmarkDiscussionAsFeatured(ClientRuntimeContext context, string listID, string topicIDs)** | void |  |
## WebAppExtUrlPair Class

Namespace: Microsoft.SharePoint.Client.Utilities

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Ext** | string |  |
| **WacUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## WebAppUrlsByAction Class

Namespace: Microsoft.SharePoint.Client.Utilities

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Action** | string |  |
| **UrlsByExt** | IList<[WebAppExtUrlPair](#webappexturlpair-class)> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## WikiPageCreationInformation Class

Namespace: Microsoft.SharePoint.Client.Utilities

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ServerRelativeUrl** | string |  |
| **WikiHtmlContent** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## WopiHostUtility Class

Namespace: Microsoft.SharePoint.Client.Utilities



### Methods

| Name | Returns | Summary |
|---|---|---|
| **GenerateFileBundle(ClientRuntimeContext context)** | ClientResult<string> |  |
| **GetFileHandlerWopiTargetPropertiesByUrl(ClientRuntimeContext context, string fileUrl, string appId)** | [FileHandlerWopiProperties](#filehandlerwopiproperties-class) |  |
| **GetWebApplicationUrls(ClientRuntimeContext context, string appNames, string actions)** | IList<[WopiWebAppProperties](#wopiwebappproperties-class)> |  |
| **GetWopiOrigins(ClientRuntimeContext context)** | IList<string> |  |
| **GetWopiTargetPropertiesByUrl(ClientRuntimeContext context, string fileUrl, [SPWOPIFrameAction](#spwopiframeaction-enum) requestedAction)** | [WopiProperties](#wopiproperties-class) |  |
## WopiProperties Class

Namespace: Microsoft.SharePoint.Client.Utilities

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AccessToken** | string |  |
| **AccessTokenTtl** | long |  |
| **AppIconUrl** | string |  |
| **ErrorMessageToDisplay** | string |  |
| **RedirectUrl** | string |  |
| **WebApplicationUrl** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **WopiProperties(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## WopiPropertiesPropertyNames Class

Namespace: Microsoft.SharePoint.Client.Utilities



### Fields

| Name | Type | Summary |
|---|---|---|
| **AccessToken** | string |  |
| **AccessTokenTtl** | string |  |
| **AppIconUrl** | string |  |
| **ErrorMessageToDisplay** | string |  |
| **RedirectUrl** | string |  |
| **WebApplicationUrl** | string |  |
## WopiWebAppProperties Class

Namespace: Microsoft.SharePoint.Client.Utilities

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **App** | string |  |
| **BootstrapperUrl** | string |  |
| **ListByAction** | IList<[WebAppUrlsByAction](#webappurlsbyaction-class)> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## LimitedWebPartManager Class

Namespace: Microsoft.SharePoint.Client.WebParts

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **HasPersonalizedParts** | bool |  |
| **HasWebPartConnections** | bool |  |
| **Scope** | [PersonalizationScope](#personalizationscope-enum) |  |
| **WebParts** | [WebPartDefinitionCollection](#webpartdefinitioncollection-class) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **LimitedWebPartManager(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **AddWebPart([WebPart](#webpart-class) webPart, string zoneId, int zoneIndex)** | [WebPartDefinition](#webpartdefinition-class) |  |
| **ExportWebPart(Guid webPartId)** | ClientResult<string> |  |
| **ExportWebPartEx(Guid webPartId)** | ClientResult<string> |  |
| **ImportWebPart(string webPartXml)** | [WebPartDefinition](#webpartdefinition-class) |  |
## LimitedWebPartManagerObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client.WebParts



### Fields

| Name | Type | Summary |
|---|---|---|
| **WebParts** | string |  |
## LimitedWebPartManagerPropertyNames Class

Namespace: Microsoft.SharePoint.Client.WebParts



### Fields

| Name | Type | Summary |
|---|---|---|
| **HasPersonalizedParts** | string |  |
| **HasWebPartConnections** | string |  |
| **Scope** | string |  |
## PersonalizationScope Enum

Namespace: Microsoft.SharePoint.Client.WebParts



### Values

| Name | Summary |
|---|---|
| **User** |  |
| **Shared** |  |
## TileData Class

Namespace: Microsoft.SharePoint.Client.WebParts

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **BackgroundCollageImageLocations** | IEnumerable<string> |  |
| **BackgroundImageLocation** | string |  |
| **BackgroundImageRendersAsIcon** | bool |  |
| **BodyText** | string |  |
| **Description** | string |  |
| **HoverDisabled** | bool |  |
| **ID** | int |  |
| **IsWide** | bool |  |
| **LinkLocation** | string |  |
| **TileOrder** | int |  |
| **Title** | string |  |
| **TransparentOverlay** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## WebPart Class

Namespace: Microsoft.SharePoint.Client.WebParts

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ExportMode** | [WebPartExportMode](#webpartexportmode-enum) |  |
| **Hidden** | bool |  |
| **IsClosed** | bool |  |
| **Properties** | [PropertyValues](#propertyvalues-class) |  |
| **Subtitle** | string |  |
| **Title** | string |  |
| **TitleUrl** | string |  |
| **ZoneIndex** | int |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **WebPart(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## WebPartDefinition Class

Namespace: Microsoft.SharePoint.Client.WebParts

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Id** | Guid |  |
| **WebPart** | [WebPart](#webpart-class) |  |
| **ZoneId** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **WebPartDefinition(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **CloseWebPart()** | void |  |
| **DeleteWebPart()** | void |  |
| **MoveWebPartTo(string zoneID, int zoneIndex)** | void |  |
| **OpenWebPart()** | void |  |
| **SaveWebPartChanges()** | void |  |
## WebPartDefinitionCollection Class

Namespace: Microsoft.SharePoint.Client.WebParts

Base class: ClientObjectCollection<[WebPartDefinition](#webpartdefinition-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [WebPartDefinition](#webpartdefinition-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **WebPartDefinitionCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetByControlId(string controlId)** | [WebPartDefinition](#webpartdefinition-class) |  |
| **GetById(Guid id)** | [WebPartDefinition](#webpartdefinition-class) |  |
## WebPartDefinitionObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client.WebParts



### Fields

| Name | Type | Summary |
|---|---|---|
| **WebPart** | string |  |
## WebPartDefinitionPropertyNames Class

Namespace: Microsoft.SharePoint.Client.WebParts



### Fields

| Name | Type | Summary |
|---|---|---|
| **Id** | string |  |
| **ZoneId** | string |  |
## WebPartExportMode Enum

Namespace: Microsoft.SharePoint.Client.WebParts



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **All** |  |
| **NonSensitiveData** |  |
## WebPartObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Client.WebParts



### Fields

| Name | Type | Summary |
|---|---|---|
| **Properties** | string |  |
## WebPartPropertyNames Class

Namespace: Microsoft.SharePoint.Client.WebParts



### Fields

| Name | Type | Summary |
|---|---|---|
| **ExportMode** | string |  |
| **Hidden** | string |  |
| **IsClosed** | string |  |
| **Subtitle** | string |  |
| **Title** | string |  |
| **TitleUrl** | string |  |
| **ZoneIndex** | string |  |
## WorkflowAssociation Class

Namespace: Microsoft.SharePoint.Client.Workflow

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AllowManual** | bool |  |
| **AssociationData** | string |  |
| **AutoStartChange** | bool |  |
| **AutoStartCreate** | bool |  |
| **BaseId** | Guid |  |
| **Created** | DateTime |  |
| **Description** | string |  |
| **Enabled** | bool |  |
| **HistoryListTitle** | string |  |
| **Id** | Guid |  |
| **InstantiationUrl** | string |  |
| **InternalName** | string |  |
| **IsDeclarative** | bool |  |
| **ListId** | Guid |  |
| **Modified** | DateTime |  |
| **Name** | string |  |
| **RunningInstances** | int |  |
| **TaskListTitle** | string |  |
| **WebId** | Guid |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **WorkflowAssociation(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **DeleteObject()** | void |  |
| **Update()** | void |  |
## WorkflowAssociationCollection Class

Namespace: Microsoft.SharePoint.Client.Workflow

Base class: ClientObjectCollection<[WorkflowAssociation](#workflowassociation-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [WorkflowAssociation](#workflowassociation-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **WorkflowAssociationCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Add([WorkflowAssociationCreationInformation](#workflowassociationcreationinformation-class) parameters)** | [WorkflowAssociation](#workflowassociation-class) |  |
| **GetById(Guid associationId)** | [WorkflowAssociation](#workflowassociation-class) |  |
| **GetByName(string name)** | [WorkflowAssociation](#workflowassociation-class) |  |
## WorkflowAssociationCreationInformation Class

Namespace: Microsoft.SharePoint.Client.Workflow

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ContentTypeAssociationHistoryListName** | string |  |
| **ContentTypeAssociationTaskListName** | string |  |
| **HistoryList** | [List](#list-class) |  |
| **Name** | string |  |
| **TaskList** | [List](#list-class) |  |
| **Template** | [WorkflowTemplate](#workflowtemplate-class) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## WorkflowAssociationPropertyNames Class

Namespace: Microsoft.SharePoint.Client.Workflow



### Fields

| Name | Type | Summary |
|---|---|---|
| **AllowManual** | string |  |
| **AssociationData** | string |  |
| **AutoStartChange** | string |  |
| **AutoStartCreate** | string |  |
| **BaseId** | string |  |
| **Created** | string |  |
| **Description** | string |  |
| **Enabled** | string |  |
| **HistoryListTitle** | string |  |
| **Id** | string |  |
| **InstantiationUrl** | string |  |
| **InternalName** | string |  |
| **IsDeclarative** | string |  |
| **ListId** | string |  |
| **Modified** | string |  |
| **Name** | string |  |
| **RunningInstances** | string |  |
| **TaskListTitle** | string |  |
| **WebId** | string |  |
## WorkflowTemplate Class

Namespace: Microsoft.SharePoint.Client.Workflow

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AllowManual** | bool |  |
| **AssociationUrl** | string |  |
| **AutoStartChange** | bool |  |
| **AutoStartCreate** | bool |  |
| **Description** | string |  |
| **Id** | Guid |  |
| **IsDeclarative** | bool |  |
| **Name** | string |  |
| **PermissionsManual** | [BasePermissions](#basepermissions-class) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **WorkflowTemplate(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## WorkflowTemplateCollection Class

Namespace: Microsoft.SharePoint.Client.Workflow

Base class: ClientObjectCollection<[WorkflowTemplate](#workflowtemplate-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [WorkflowTemplate](#workflowtemplate-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **WorkflowTemplateCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetById(Guid templateId)** | [WorkflowTemplate](#workflowtemplate-class) |  |
| **GetByName(string name)** | [WorkflowTemplate](#workflowtemplate-class) |  |
## WorkflowTemplatePropertyNames Class

Namespace: Microsoft.SharePoint.Client.Workflow



### Fields

| Name | Type | Summary |
|---|---|---|
| **AllowManual** | string |  |
| **AssociationUrl** | string |  |
| **AutoStartChange** | string |  |
| **AutoStartCreate** | string |  |
| **Description** | string |  |
| **Id** | string |  |
| **IsDeclarative** | string |  |
| **Name** | string |  |
| **PermissionsManual** | string |  |
## DependencyPropertyType Enum

Namespace: Microsoft.SharePoint.ClientSideComponent



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Image** |  |
| **Document** |  |
| **List** |  |
| **Feature** |  |
| **Link** |  |
| **SpfxSolution** |  |
| **Web** |  |
| **M365Group** |  |
| **Page** |  |
| **Folder** |  |
## HostedApp Class

Namespace: Microsoft.SharePoint.ClientSideComponent

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **HostedApp(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## HostedAppAddResponse Class

Namespace: Microsoft.SharePoint.ClientSideComponent

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **itemId** | int |  |
| **shareLinkUrl** | string |  |
| **shareWebPath** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **HostedAppAddResponse(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## HostedAppAddResponsePropertyNames Class

Namespace: Microsoft.SharePoint.ClientSideComponent



### Fields

| Name | Type | Summary |
|---|---|---|
| **itemId** | string |  |
| **shareLinkUrl** | string |  |
| **shareWebPath** | string |  |
## HostedAppsManager Class

Namespace: Microsoft.SharePoint.ClientSideComponent

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **HostedAppsManager(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## Spfx3rdPartyCustomPrincipalInfo Class

Namespace: Microsoft.SharePoint.ClientSideComponent

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AppId** | string |  |
| **AppUri** | string |  |
| **ClientSecret** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **Spfx3rdPartyCustomPrincipalInfo(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## Spfx3rdPartyCustomPrincipalInfoPropertyNames Class

Namespace: Microsoft.SharePoint.ClientSideComponent



### Fields

| Name | Type | Summary |
|---|---|---|
| **AppId** | string |  |
| **AppUri** | string |  |
| **ClientSecret** | string |  |
## StorageEntity Class

Namespace: Microsoft.SharePoint.ClientSideComponent

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Comment** | string |  |
| **Description** | string |  |
| **Value** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **StorageEntity(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## StorageEntityPropertyNames Class

Namespace: Microsoft.SharePoint.ClientSideComponent



### Fields

| Name | Type | Summary |
|---|---|---|
| **Comment** | string |  |
| **Description** | string |  |
| **Value** | string |  |
## CommentsDisabledScope Enum

Namespace: Microsoft.SharePoint.Comments



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Item** |  |
| **Web** |  |
| **Tenant** |  |
| **Site** |  |
## SPActiveContainerCollection Class

Namespace: Microsoft.SharePoint.Containers

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ContainerCollection** | IList<[SPActiveContainerProperties](#spactivecontainerproperties-class)> |  |
| **PagingToken** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPActiveContainerMemberProperties Class

Namespace: Microsoft.SharePoint.Containers

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPActiveContainerProperties Class

Namespace: Microsoft.SharePoint.Containers

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ApplicationName** | string |  |
| **ArchivedBy** | string |  |
| **ArchiveReadOnlyReason** | [SPContainerReadOnlyReason](#spcontainerreadonlyreason-enum) |  |
| **ArchiveStatus** | string |  |
| **ContainerApiUrl** | string |  |
| **ContainerId** | string |  |
| **ContainerName** | string |  |
| **ContainerRedirectUrl** | string |  |
| **ContainerSiteUrl** | string |  |
| **ContainerTypeId** | Guid |  |
| **CreatedBy** | string |  |
| **CreatedOn** | string |  |
| **DeletedOn** | string |  |
| **Description** | string |  |
| **LastArchivedDateTime** | string |  |
| **OpticalCharacterRecognitionEnabled** | bool |  |
| **Owners** | IList<[SPActiveContainerMemberProperties](#spactivecontainermemberproperties-class)> |  |
| **OwnersCount** | int |  |
| **OwnershipType** | string |  |
| **OwningApplicationId** | Guid |  |
| **PrincipalOwnerIdentifier** | string |  |
| **PublisherName** | string |  |
| **Readers** | IList<[SPActiveContainerMemberProperties](#spactivecontainermemberproperties-class)> |  |
| **ReadOnlyReason** | [SPContainerReadOnlyReason](#spcontainerreadonlyreason-enum) |  |
| **SensitivityLabel** | string |  |
| **Status** | string |  |
| **StorageMaximumLevel** | long |  |
| **StorageUsed** | long |  |
| **Writers** | IList<[SPActiveContainerMemberProperties](#spactivecontainermemberproperties-class)> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPContainerReadOnlyReason Enum

Namespace: Microsoft.SharePoint.Containers



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **NotGovernableByAdmin** |  |
| **CompliancePolicyHold** |  |
| **FirstPartyContainerNotSupported** |  |
| **BillingNotConfiguredOrInactive** |  |
## TemplateAPI Class

Namespace: Microsoft.SharePoint.ContentSolution.API

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **TemplateAPI(ClientRuntimeContext context)** |  |
| **TemplateAPI(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **CreateTemplateUsingStream([CreateTemplateUsingStreamRequest](#createtemplateusingstreamrequest-class) request, Stream contentStream)** | ClientResult<[Template](#template-class)> |  |
## DocumentField Class

Namespace: Microsoft.SharePoint.ContentSolution.Models.Entities

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AdditionalFieldsData** | string |  |
| **ColumnId** | string |  |
| **DataType** | string |  |
| **Description** | string |  |
| **DisplayName** | string |  |
| **Id** | string |  |
| **InsertionsCount** | int |  |
| **IsColumnMappingActive** | bool |  |
| **IsMandatory** | bool |  |
| **Name** | string |  |
| **Source** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## Template Class

Namespace: Microsoft.SharePoint.ContentSolution.Models.Entities

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FullUrl** | string |  |
| **Id** | Guid |  |
| **IsEncrypted** | bool |  |
| **ListItemId** | int |  |
| **Name** | string |  |
| **ServerRelativeUrl** | string |  |
| **Status** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AddTemplateFieldsRequest Class

Namespace: Microsoft.SharePoint.ContentSolution.Models.Requests

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Fields** | IList<[FieldInput](#fieldinput-class)> |  |
| **TemplateId** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CreateTemplateRequest Class

Namespace: Microsoft.SharePoint.ContentSolution.Models.Requests

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DocumentLocation** | [DocumentLocation](#documentlocation-class) |  |
| **Fields** | IList<[FieldInput](#fieldinput-class)> |  |
| **FormId** | string |  |
| **SourceFileReference** | [FileReference](#filereference-class) |  |
| **TemplateName** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CreateTemplateUsingStreamRequest Class

Namespace: Microsoft.SharePoint.ContentSolution.Models.Requests

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DocumentFolderId** | int |  |
| **DocumentLibraryId** | Guid |  |
| **DocumentSiteId** | Guid |  |
| **DocumentWebId** | Guid |  |
| **Fields** | IList<[FieldInput](#fieldinput-class)> |  |
| **FormId** | string |  |
| **TemplateName** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## DocumentLocation Class

Namespace: Microsoft.SharePoint.ContentSolution.Models.Requests

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FolderId** | int |  |
| **LibraryId** | Guid |  |
| **SiteId** | Guid |  |
| **WebId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FieldInput Class

Namespace: Microsoft.SharePoint.ContentSolution.Models.Requests

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AdditionalFieldsData** | string |  |
| **ColumnId** | string |  |
| **DataType** | string |  |
| **Description** | string |  |
| **DisplayName** | string |  |
| **IsColumnMappingActive** | bool |  |
| **IsMandatory** | bool |  |
| **Name** | string |  |
| **Source** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FieldsVersionType Enum

Namespace: Microsoft.SharePoint.ContentSolution.Models.Requests



### Values

| Name | Summary |
|---|---|
| **Current** |  |
| **Published** |  |
## FieldUpdate Class

Namespace: Microsoft.SharePoint.ContentSolution.Models.Requests

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AdditionalFieldsData** | string |  |
| **DataType** | string |  |
| **Description** | string |  |
| **DisplayName** | string |  |
| **IsColumnMappingActive** | bool |  |
| **IsMandatory** | bool |  |
| **Name** | string |  |
| **Source** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FileReference Class

Namespace: Microsoft.SharePoint.ContentSolution.Models.Requests

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **LibraryId** | Guid |  |
| **SiteId** | Guid |  |
| **UniqueId** | Guid |  |
| **WebId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## UpdateTemplateFieldRequest Class

Namespace: Microsoft.SharePoint.ContentSolution.Models.Requests

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FieldId** | string |  |
| **TemplateId** | string |  |
| **UpdatedField** | [FieldUpdate](#fieldupdate-class) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ContentControlStdContent Class

Namespace: Microsoft.SharePoint.ContentSolution.Models.Responses

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ContentControlId** | string |  |
| **StdContent** | string |  |
| **Tag** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ShortcutInformation Class

Namespace: Microsoft.SharePoint.Deployment

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AddedById** | int |  |
| **Id** | Guid |  |
| **Name** | string |  |
| **Scenario** | [AtoScenario](#atoscenario-enum) |  |
| **TimeCreated** | DateTime |  |
| **TimeLastModified** | DateTime |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## NewsSourceType Enum

Namespace: Microsoft.SharePoint.EmployeeEngagement



### Values

| Name | Summary |
|---|---|
| **CurrentSiteNews** |  |
| **CurrentSiteHubNews** |  |
| **BoostedAndOrganizationNews** |  |
## OOBContentChoice Enum

Namespace: Microsoft.SharePoint.EmployeeEngagement



### Values

| Name | Summary |
|---|---|
| **FLW** |  |
| **IW** |  |
## VivaExperienceType Enum

Namespace: Microsoft.SharePoint.EmployeeEngagement



### Values

| Name | Summary |
|---|---|
| **FallBackToRootSite** |  |
| **BackendSite** |  |
| **HomeSite** |  |
## AddAuditTrailEntryModel Class

Namespace: Microsoft.SharePoint.ESign.Models.Requests

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **action** | string |  |
| **actionDateTime** | DateTime |  |
| **documentId** | Guid |  |
| **isEntryVisible** | bool |  |
| **location** | string |  |
| **name** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CancelAgreementModel Class

Namespace: Microsoft.SharePoint.ESign.Models.Requests

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **documentId** | Guid |  |
| **reason** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CompleteAgreementModelV4 Class

Namespace: Microsoft.SharePoint.ESign.Models.Requests

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **documentId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CreateAgreementModelV2 Class

Namespace: Microsoft.SharePoint.ESign.Models.Requests

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **agreementId** | Guid |  |
| **agreementSource** | string |  |
| **documents** | string |  |
| **documentSource** | string |  |
| **expirationDateTime** | DateTime |  |
| **formFieldSets** | string |  |
| **locale** | string |  |
| **message** | string |  |
| **name** | string |  |
| **recipientSets** | string |  |
| **signingMode** | string |  |
| **targetFolderUri** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## DeclineAgreementModel Class

Namespace: Microsoft.SharePoint.ESign.Models.Requests

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **documentId** | Guid |  |
| **reason** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## InitializeAgreementModel Class

Namespace: Microsoft.SharePoint.ESign.Models.Requests

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **agreementId** | Guid |  |
| **documents** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## InitializeWriteBackModel Class

Namespace: Microsoft.SharePoint.ESign.Models.Requests

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **documents** | string |  |
| **providerName** | string |  |
| **scheduledCleanUp** | int |  |
| **selectedLocation** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SignAgreementModel Class

Namespace: Microsoft.SharePoint.ESign.Models.Requests

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **agreements** | string |  |
| **documentId** | Guid |  |
| **signatureFields** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## UpdateAuditTrailEntryModel Class

Namespace: Microsoft.SharePoint.ESign.Models.Requests

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **auditTrailEntryId** | Guid |  |
| **documentId** | Guid |  |
| **shouldRemoveEntry** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## UpdateWriteBackFileModel Class

Namespace: Microsoft.SharePoint.ESign.Models.Requests

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **fileName** | string |  |
| **listItemId** | string |  |
| **url** | string |  |
| **workItemId** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## WriteBackLocationModel Class

Namespace: Microsoft.SharePoint.ESign.Models.Requests

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **title** | string |  |
| **uri** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ErrorCode Enum

Namespace: Microsoft.SharePoint.FilePublish.Model



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **UnknownError** |  |
| **FileNotFound** |  |
| **InsufficientPermissions** |  |
| **InvalidOperation** |  |
| **Unsupported** |  |
| **AccessDeniedForDestination** |  |
| **UnsupportedForPrivateTeamsChannel** |  |
| **UnsupportedForWebTemplate** |  |
## FileStatus Class

Namespace: Microsoft.SharePoint.FilePublish.Model

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ErrorCode** | [ErrorCode](#errorcode-enum) |  |
| **InitialCreation** | bool |  |
| **ListItemId** | int |  |
| **ParentListId** | Guid |  |
| **Path** | [ResourcePath](#resourcepath-class) |  |
| **Succeeded** | bool |  |
| **UniqueId** | Guid |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **FileStatus(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## FileStatusPropertyNames Class

Namespace: Microsoft.SharePoint.FilePublish.Model



### Fields

| Name | Type | Summary |
|---|---|---|
| **ErrorCode** | string |  |
| **InitialCreation** | string |  |
| **ListItemId** | string |  |
| **ParentListId** | string |  |
| **Path** | string |  |
| **Succeeded** | string |  |
| **UniqueId** | string |  |
## RemovedStatus Class

Namespace: Microsoft.SharePoint.FilePublish.Model

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ErrorCode** | [ErrorCode](#errorcode-enum) |  |
| **FoundAndRemovedFile** | bool |  |
| **Succeeded** | bool |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **RemovedStatus(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## RemovedStatusPropertyNames Class

Namespace: Microsoft.SharePoint.FilePublish.Model



### Fields

| Name | Type | Summary |
|---|---|---|
| **ErrorCode** | string |  |
| **FoundAndRemovedFile** | string |  |
| **Succeeded** | string |  |
## GroupSiteRelationship Enum

Namespace: Microsoft.SharePoint.Groups



### Values

| Name | Summary |
|---|---|
| **Healthy** |  |
| **DuplicateSite** |  |
| **GroupNotFound** |  |
| **Disconnected** |  |
## BaseGptRequestOptions Class

Namespace: Microsoft.SharePoint.Internal

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FrequencyPenalty** | double |  |
| **MaxCompletionTokens** | int |  |
| **MaxTokens** | int |  |
| **PresencePenalty** | double |  |
| **ReasoningEffort** | string |  |
| **Stop** | string |  |
| **Temperature** | double |  |
| **TopP** | double |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## BaseGptResponse Class

Namespace: Microsoft.SharePoint.Internal

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Created** | long |  |
| **Id** | string |  |
| **Model** | string |  |
| **ObjectType** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ChatGptRequestOptions Class

Namespace: Microsoft.SharePoint.Internal

Base class: [BaseGptRequestOptions](#basegptrequestoptions-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **Messages** | IList<[MessageEntry](#messageentry-class)> |  |
| **TypeId** | string |  |
| **FrequencyPenalty** | double |  |
| **MaxCompletionTokens** | int |  |
| **MaxTokens** | int |  |
| **PresencePenalty** | double |  |
| **ReasoningEffort** | string |  |
| **Stop** | string |  |
| **Temperature** | double |  |
| **TopP** | double |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ChatGptResponse Class

Namespace: Microsoft.SharePoint.Internal

Base class: [BaseGptResponse](#basegptresponse-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **Choices** | IList<[ChatGptResponseChoice](#chatgptresponsechoice-class)> |  |
| **Usage** | [GptResponseUsage](#gptresponseusage-class) |  |
| **TypeId** | string |  |
| **Created** | long |  |
| **Id** | string |  |
| **Model** | string |  |
| **ObjectType** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ChatGptResponseChoice Class

Namespace: Microsoft.SharePoint.Internal

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FinishReason** | string |  |
| **Index** | int |  |
| **Message** | [MessageEntry](#messageentry-class) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ChatMessageRole Enum

Namespace: Microsoft.SharePoint.Internal



### Values

| Name | Summary |
|---|---|
| **assistant** |  |
| **system** |  |
| **user** |  |
## ContentPart Class

Namespace: Microsoft.SharePoint.Internal

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ContentType** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## GptAsyncExecuteResponse Class

Namespace: Microsoft.SharePoint.Internal

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **RequestMetadata** | string |  |
| **Response** | [ChatGptResponse](#chatgptresponse-class) |  |
| **Status** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## GptAsyncSubmitResponse Class

Namespace: Microsoft.SharePoint.Internal

Base class: [BaseGptResponse](#basegptresponse-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **ErrorMessage** | string |  |
| **FailureReason** | string |  |
| **Status** | string |  |
| **TypeId** | string |  |
| **Created** | long |  |
| **Id** | string |  |
| **Model** | string |  |
| **ObjectType** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## GptEmbeddingsRequestOptions Class

Namespace: Microsoft.SharePoint.Internal

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Input** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## GptEmbeddingsResponse Class

Namespace: Microsoft.SharePoint.Internal

Base class: [BaseGptResponse](#basegptresponse-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **Data** | IList<[GptEmbeddingsResponseData](#gptembeddingsresponsedata-class)> |  |
| **Usage** | [GptResponseUsage](#gptresponseusage-class) |  |
| **TypeId** | string |  |
| **Created** | long |  |
| **Id** | string |  |
| **Model** | string |  |
| **ObjectType** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## GptEmbeddingsResponseData Class

Namespace: Microsoft.SharePoint.Internal

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Embedding** | float[] |  |
| **Index** | int |  |
| **Object** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## GptRequestOptions Class

Namespace: Microsoft.SharePoint.Internal

Base class: [BaseGptRequestOptions](#basegptrequestoptions-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **BestOf** | int |  |
| **Prompt** | string |  |
| **TypeId** | string |  |
| **FrequencyPenalty** | double |  |
| **MaxCompletionTokens** | int |  |
| **MaxTokens** | int |  |
| **PresencePenalty** | double |  |
| **ReasoningEffort** | string |  |
| **Stop** | string |  |
| **Temperature** | double |  |
| **TopP** | double |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## GptResponse Class

Namespace: Microsoft.SharePoint.Internal

Base class: [BaseGptResponse](#basegptresponse-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **Choices** | IList<[GptResponseChoice](#gptresponsechoice-class)> |  |
| **Usage** | [GptResponseUsage](#gptresponseusage-class) |  |
| **TypeId** | string |  |
| **Created** | long |  |
| **Id** | string |  |
| **Model** | string |  |
| **ObjectType** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## GptResponseChoice Class

Namespace: Microsoft.SharePoint.Internal

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FinishReason** | string |  |
| **Index** | int |  |
| **Text** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## GptResponseUsage Class

Namespace: Microsoft.SharePoint.Internal

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CompletionTokens** | int |  |
| **PromptTokens** | int |  |
| **PromptTokensDetails** | [PromptTokenDetails](#prompttokendetails-class) |  |
| **TotalTokens** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ImageContentPart Class

Namespace: Microsoft.SharePoint.Internal

Base class: [ContentPart](#contentpart-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **ImageUrl** | [ImageUrl](#imageurl-class) |  |
| **TypeId** | string |  |
| **ContentType** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ImageUrl Class

Namespace: Microsoft.SharePoint.Internal

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Detail** | string |  |
| **Url** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## MessageEntry Class

Namespace: Microsoft.SharePoint.Internal

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Content** | string |  |
| **ContentParts** | IList<[ContentPart](#contentpart-class)> |  |
| **Role** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## PromptTokenDetails Class

Namespace: Microsoft.SharePoint.Internal

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CachedTokens** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## StickyRoutingOptions Class

Namespace: Microsoft.SharePoint.Internal

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **InteractionId** | string |  |
| **SessionId** | string |  |
| **SessionTicket** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TextContentPart Class

Namespace: Microsoft.SharePoint.Internal

Base class: [ContentPart](#contentpart-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **Text** | string |  |
| **TypeId** | string |  |
| **ContentType** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## DocumentPublishRequest Class

Namespace: Microsoft.SharePoint.KnowledgeSite.Models

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **publishReason** | string |  |
| **sourceFileName** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## DocumentPublishResponse Class

Namespace: Microsoft.SharePoint.KnowledgeSite.Models

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **documentUrl** | string |  |
| **message** | string |  |
| **publishedDate** | DateTime |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## DocumentUnpublishRequest Class

Namespace: Microsoft.SharePoint.KnowledgeSite.Models

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **fileName** | string |  |
| **unpublishReason** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## DocumentUnpublishResponse Class

Namespace: Microsoft.SharePoint.KnowledgeSite.Models

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **documentUrl** | string |  |
| **message** | string |  |
| **unpublishedDate** | DateTime |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SiteCollectionAppCatalogAllowedCollection Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery

Base class: ClientObjectCollection<[SiteCollectionAppCatalogAllowedItem](#sitecollectionappcatalogalloweditem-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [SiteCollectionAppCatalogAllowedItem](#sitecollectionappcatalogalloweditem-class) |  |
| **ElementType** | Type |  |
| **Expression** | Expression |  |
| **Provider** | IQueryProvider |  |
| **AreItemsAvailable** | bool |  |
| **Count** | int |  |
| **Data** | List<Object> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **SiteCollectionAppCatalogAllowedCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Add(string absolutePath)** | [SiteCollectionAppCatalogAllowedItem](#sitecollectionappcatalogalloweditem-class) |  |
| **GetById(Guid siteId)** | [SiteCollectionAppCatalogAllowedItem](#sitecollectionappcatalogalloweditem-class) |  |
| **Remove(string absolutePath)** | void |  |
| **RemoveById(Guid siteId)** | void |  |
## SiteCollectionAppCatalogAllowedItem Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AbsoluteUrl** | string |  |
| **ErrorMessage** | string |  |
| **SiteID** | Guid |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **SiteCollectionAppCatalogAllowedItem(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SiteCollectionAppCatalogAllowedItemPropertyNames Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery



### Fields

| Name | Type | Summary |
|---|---|---|
| **AbsoluteUrl** | string |  |
| **ErrorMessage** | string |  |
| **SiteID** | string |  |
## SiteCollectionCorporateCatalogAccessor Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **SiteCollectionCorporateCatalogAccessor(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SPAddinInstanceInfo Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **appIdentifier** | string |  |
| **appInstanceId** | Guid |  |
| **appSource** | string |  |
| **appWebFullUrl** | string |  |
| **appWebId** | Guid |  |
| **appWebName** | string |  |
| **assetId** | string |  |
| **creationTimeUtc** | DateTime |  |
| **currentSiteId** | Guid |  |
| **currentWebId** | Guid |  |
| **currentWebName** | string |  |
| **currentWebUrl** | string |  |
| **installedBy** | string |  |
| **installedSiteId** | Guid |  |
| **installedWebId** | Guid |  |
| **installedWebName** | string |  |
| **installedWebUrl** | string |  |
| **launchUrl** | string |  |
| **licensePurchaseTime** | DateTime |  |
| **locale** | string |  |
| **productId** | Guid |  |
| **purchaserIdentity** | string |  |
| **status** | string |  |
| **tenantAppData** | string |  |
| **tenantAppDataUpdateTime** | DateTime |  |
| **title** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPAddinPermissionFailedInfo Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **appIdentifier** | string |  |
| **errorMessage** | string |  |
| **serverRelativeUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPAddinPermissionInfo Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **absoluteUrl** | string |  |
| **allowAppOnly** | bool |  |
| **appIdentifier** | string |  |
| **serverRelativeUrl** | string |  |
| **siteCollectionScopedPermissions** | IList<[SPSiteCollectionScopedPermissionInfo](#spsitecollectionscopedpermissioninfo-class)> |  |
| **tenantScopedPermissions** | IList<[SPTenantScopedPermissionInfo](#sptenantscopedpermissioninfo-class)> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPAddinPermissionRequest Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **appIdentifiers** | IList<string> |  |
| **serverRelativeUrl** | string |  |
| **url** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPAddinPermissionResponse Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **addinPermissions** | IList<[SPAddinPermissionInfo](#spaddinpermissioninfo-class)> |  |
| **failedAddins** | IList<[SPAddinPermissionFailedInfo](#spaddinpermissionfailedinfo-class)> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPAddinPrincipalInfo Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **absoluteUrl** | string |  |
| **appIdentifier** | string |  |
| **serverRelativeUrl** | string |  |
| **title** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPAppAddAndDeployResponseInfomation Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **IsFirstTimeDeployed** | bool |  |
| **ListId** | string |  |
| **ListItemId** | string |  |
| **ListItemUniqueId** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPAvailableAddinsResponse Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **addins** | IList<[SPAddinInstanceInfo](#spaddininstanceinfo-class)> |  |
| **errorsWithServerRelativeUrl** | IList<[SPErrorWithServerRelativeUrl](#sperrorwithserverrelativeurl-class)> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPErrorWithServerRelativeUrl Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **errorMessage** | string |  |
| **serverRelativeUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPFailToTriggerUninstallAddinJobResponse Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **appInstanceId** | Guid |  |
| **errorMessage** | string |  |
| **serverRelativeUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPGetAddinPrincipalsResponse Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **addinPrincipals** | IList<[SPAddinPrincipalInfo](#spaddinprincipalinfo-class)> |  |
| **errorsWithServerRelativeUrl** | IList<[SPErrorWithServerRelativeUrl](#sperrorwithserverrelativeurl-class)> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPSiteCollectionScopedPermissionInfo Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **listId** | Guid |  |
| **right** | string |  |
| **siteId** | Guid |  |
| **webId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPStoreAppCreateByIdInformation Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CallerId** | string |  |
| **CMU** | string |  |
| **isUpdatingApp** | bool |  |
| **Overwrite** | bool |  |
| **SkipFeatureDeployment** | bool |  |
| **StoreAssetId** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPStoreAppRequestInformation Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AssetId** | string |  |
| **BillingMarket** | string |  |
| **ContentMarket** | string |  |
| **InstallationSiteId** | Guid |  |
| **InstallationWebId** | Guid |  |
| **Justification** | string |  |
| **RequestType** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPStoreAppResponseInformation Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ItemId** | string |  |
| **ListId** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPTenantScopedPermissionInfo Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **feature** | string |  |
| **id** | Guid |  |
| **right** | string |  |
| **scope** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPTriggeredUninstallAddinJobResponse Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **absoluteUrl** | string |  |
| **appInstanceId** | Guid |  |
| **serverRelativeUrl** | string |  |
| **uninstallJobId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPUninstallAddinErrorDetail Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **correlationId** | Guid |  |
| **detail** | string |  |
| **exceptionMessage** | string |  |
| **source** | string |  |
| **type** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPUninstallAddinJobDetail Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **absoluteUrl** | string |  |
| **appInstanceId** | Guid |  |
| **errorDetails** | IList<[SPUninstallAddinErrorDetail](#spuninstalladdinerrordetail-class)> |  |
| **jobId** | Guid |  |
| **serverRelativeUrl** | string |  |
| **siteId** | Guid |  |
| **taskStartTime** | DateTime |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPUninstallAddinResponse Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **executing** | IList<[SPTriggeredUninstallAddinJobResponse](#sptriggereduninstalladdinjobresponse-class)> |  |
| **failed** | IList<[SPFailToTriggerUninstallAddinJobResponse](#spfailtotriggeruninstalladdinjobresponse-class)> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## StoreAppCreationInformation Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery

Base class: [FileCreationInformation](#filecreationinformation-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **IconUrl** | string |  |
| **Publisher** | string |  |
| **ShortDescription** | string |  |
| **StoreAssetId** | string |  |
| **TypeId** | string |  |
| **Content** | byte[] |  |
| **ContentStream** | Stream |  |
| **Overwrite** | bool |  |
| **Url** | string |  |
| **XorHash** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TeamsPackageDownload Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **TeamsPackageDownload(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## TenantCorporateCatalogAccessor Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **SiteCollectionAppCatalogsSites** | [SiteCollectionAppCatalogAllowedCollection](#sitecollectionappcatalogallowedcollection-class) |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **TenantCorporateCatalogAccessor(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## TenantCorporateCatalogAccessorObjectPropertyNames Class

Namespace: Microsoft.SharePoint.Marketplace.CorporateCuratedGallery



### Fields

| Name | Type | Summary |
|---|---|---|
| **SiteCollectionAppCatalogsSites** | string |  |
## NavigationSource Enum

Namespace: Microsoft.SharePoint.Navigation.REST



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **TopOrHub** |  |
| **QuickLaunch** |  |
## Document Class

Namespace: Microsoft.SharePoint.News.DataModel

Base class: [NavigatableItem](#navigatableitem-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **comments** | long |  |
| **contentClass** | string |  |
| **contentTypeId** | string |  |
| **fileExtension** | string |  |
| **folder** | [Folder](#folder-class) |  |
| **itemReference** | [DocumentReference](#documentreference-class) |  |
| **lastModifiedBy** | [Person](#person-class) |  |
| **lastModifiedTime** | string |  |
| **library** | [Library](#library-class) |  |
| **liked** | bool |  |
| **likes** | long |  |
| **savedForLater** | bool |  |
| **site** | [SPOSite](#sposite-class) |  |
| **size** | long |  |
| **staticTeaser** | string |  |
| **views** | long |  |
| **TypeId** | string |  |
| **id** | string |  |
| **originalUrl** | string |  |
| **serverRedirectedUrl** | string |  |
| **url** | string |  |
| **title** | string |  |
| **type** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## DocumentReference Class

Namespace: Microsoft.SharePoint.News.DataModel

Base class: [ItemReference](#itemreference-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **uniqueId** | Guid |  |
| **TypeId** | string |  |
| **exchangeId** | string |  |
| **siteId** | Guid |  |
| **type** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## Folder Class

Namespace: Microsoft.SharePoint.News.DataModel

Base class: [NavigatableItem](#navigatableitem-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **folderId** | Guid |  |
| **TypeId** | string |  |
| **id** | string |  |
| **originalUrl** | string |  |
| **serverRedirectedUrl** | string |  |
| **url** | string |  |
| **title** | string |  |
| **type** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## Item Class

Namespace: Microsoft.SharePoint.News.DataModel

Base class: [SerializableType](#serializabletype-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **title** | string |  |
| **TypeId** | string |  |
| **type** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ItemReference Class

Namespace: Microsoft.SharePoint.News.DataModel

Base class: [SerializableType](#serializabletype-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **exchangeId** | string |  |
| **siteId** | Guid |  |
| **TypeId** | string |  |
| **type** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ItemsList Class

Namespace: Microsoft.SharePoint.News.DataModel

Base class: [SerializableType](#serializabletype-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **items** | IList<[Item](#item-class)> |  |
| **TypeId** | string |  |
| **type** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## Library Class

Namespace: Microsoft.SharePoint.News.DataModel

Base class: [NavigatableItem](#navigatableitem-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **listId** | Guid |  |
| **TypeId** | string |  |
| **id** | string |  |
| **originalUrl** | string |  |
| **serverRedirectedUrl** | string |  |
| **url** | string |  |
| **title** | string |  |
| **type** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## NavigatableItem Class

Namespace: Microsoft.SharePoint.News.DataModel

Base class: [Item](#item-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **id** | string |  |
| **originalUrl** | string |  |
| **serverRedirectedUrl** | string |  |
| **url** | string |  |
| **TypeId** | string |  |
| **title** | string |  |
| **type** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## NewsArticle Class

Namespace: Microsoft.SharePoint.News.DataModel

Base class: [Document](#document-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **author** | [Person](#person-class) |  |
| **description** | string |  |
| **firstPublishedDate** | DateTime |  |
| **imageUrl** | string |  |
| **isAuthoritativeNews** | bool |  |
| **listItemId** | string |  |
| **newsSourceType** | [NewsSourceType](#newssourcetype-enum) |  |
| **newsType** | [NewsType](#newstype-enum) |  |
| **relativeAuthorRank** | int |  |
| **TypeId** | string |  |
| **comments** | long |  |
| **contentClass** | string |  |
| **contentTypeId** | string |  |
| **fileExtension** | string |  |
| **folder** | [Folder](#folder-class) |  |
| **itemReference** | [DocumentReference](#documentreference-class) |  |
| **lastModifiedBy** | [Person](#person-class) |  |
| **lastModifiedTime** | string |  |
| **library** | [Library](#library-class) |  |
| **liked** | bool |  |
| **likes** | long |  |
| **savedForLater** | bool |  |
| **site** | [SPOSite](#sposite-class) |  |
| **size** | long |  |
| **staticTeaser** | string |  |
| **views** | long |  |
| **id** | string |  |
| **originalUrl** | string |  |
| **serverRedirectedUrl** | string |  |
| **url** | string |  |
| **title** | string |  |
| **type** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## NewsSourceType Enum

Namespace: Microsoft.SharePoint.News.DataModel



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
## NewsType Enum

Namespace: Microsoft.SharePoint.News.DataModel



### Values

| Name | Summary |
|---|---|
| **News** |  |
| **InternalNewsLink** |  |
| **ExternalNewsLink** |  |
## Person Class

Namespace: Microsoft.SharePoint.News.DataModel

Base class: [NavigatableItem](#navigatableitem-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **accountName** | string |  |
| **acronym** | string |  |
| **bannerColor** | string |  |
| **itemReference** | [PersonReference](#personreference-class) |  |
| **workEmail** | string |  |
| **TypeId** | string |  |
| **id** | string |  |
| **originalUrl** | string |  |
| **serverRedirectedUrl** | string |  |
| **url** | string |  |
| **title** | string |  |
| **type** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## PersonReference Class

Namespace: Microsoft.SharePoint.News.DataModel

Base class: [ItemReference](#itemreference-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **TypeId** | string |  |
| **exchangeId** | string |  |
| **siteId** | Guid |  |
| **type** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SerializableType Class

Namespace: Microsoft.SharePoint.News.DataModel

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **type** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOSite Class

Namespace: Microsoft.SharePoint.News.DataModel

Base class: [NavigatableItem](#navigatableitem-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **acronym** | string |  |
| **bannerColor** | string |  |
| **bannerImageUrl** | string |  |
| **contentTypeId** | string |  |
| **departmentId** | Guid |  |
| **isExternalContent** | bool |  |
| **itemReference** | [SPOSiteReference](#spositereference-class) |  |
| **language** | string |  |
| **lastModifiedTime** | DateTime |  |
| **webTemplate** | string |  |
| **TypeId** | string |  |
| **id** | string |  |
| **originalUrl** | string |  |
| **serverRedirectedUrl** | string |  |
| **url** | string |  |
| **title** | string |  |
| **type** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOSiteReference Class

Namespace: Microsoft.SharePoint.News.DataModel

Base class: [ItemReference](#itemreference-class)



### Properties

| Name | Type | Summary |
|---|---|---|
| **webId** | Guid |  |
| **TypeId** | string |  |
| **exchangeId** | string |  |
| **siteId** | Guid |  |
| **type** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOSocialListFollowedSiteItem Class

Namespace: Microsoft.SharePoint.News.DataModel

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Created** | DateTime |  |
| **GroupId** | Guid |  |
| **SiteId** | Guid |  |
| **Subtype** | int |  |
| **Title** | string |  |
| **Url** | string |  |
| **WebId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## AppDetails Class

Namespace: Microsoft.SharePoint.Packaging

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **EulaUrl** | string |  |
| **PrivacyUrl** | string |  |
| **Publisher** | string |  |
| **ShortDescription** | string |  |
| **SupportUrl** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **AppDetails(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## AppDetailsPropertyNames Class

Namespace: Microsoft.SharePoint.Packaging



### Fields

| Name | Type | Summary |
|---|---|---|
| **EulaUrl** | string |  |
| **PrivacyUrl** | string |  |
| **Publisher** | string |  |
| **ShortDescription** | string |  |
| **SupportUrl** | string |  |
## AppIconInfo Class

Namespace: Microsoft.SharePoint.Packaging

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Content** | byte[] |  |
| **MimeType** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **AppIconInfo(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## AppIconInfoPropertyNames Class

Namespace: Microsoft.SharePoint.Packaging



### Fields

| Name | Type | Summary |
|---|---|---|
| **Content** | string |  |
| **MimeType** | string |  |
## HomeSiteConfigurationParam Class

Namespace: Microsoft.SharePoint.PortalAndOrgNews

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Audiences** | Guid[] |  |
| **IsAudiencesPresent** | bool |  |
| **isGoBackToConnectionsButtonDisabled** | bool |  |
| **isInDraftMode** | bool |  |
| **IsInDraftModePresent** | bool |  |
| **IsOrderPresent** | bool |  |
| **IsTargetedLicenseTypePresent** | bool |  |
| **IsVivaBackendSite** | bool |  |
| **IsVivaBackendSitePresent** | bool |  |
| **IsVivaConnectionsDefaultStartPresent** | bool |  |
| **Order** | int |  |
| **TargetedLicenseType** | [TargetedLicenseType](#targetedlicensetype-enum) |  |
| **vivaConnectionsDefaultStart** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TargetedLicenseType Enum

Namespace: Microsoft.SharePoint.PortalAndOrgNews



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **FLW** |  |
| **IW** |  |
## SPSharingWorkItemAuthCryptoProvider Class

Namespace: Microsoft.SharePoint.Sharing.Internal

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## BAAAErrorCode Enum

Namespace: Microsoft.SharePoint.SiteManager



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Success** |  |
| **Aborted** |  |
| **AccessDenied** |  |
| **UnexpectedError** |  |
| **PreExecutionBlocked** |  |
| **NotSupported** |  |
| **InvalidPayload** |  |
## BAAATaskConcurrencePolicy Enum

Namespace: Microsoft.SharePoint.SiteManager



### Values

| Name | Summary |
|---|---|
| **AllowConcurrentAsyncTasks** |  |
| **DisallowConcurrentAsyncTasks** |  |
## BAAATaskType Enum

Namespace: Microsoft.SharePoint.SiteManager



### Values

| Name | Summary |
|---|---|
| **BulkRetire** |  |
| **ScanForMissingLinks** |  |
## ItemProviderType Enum

Namespace: Microsoft.SharePoint.SiteManager



### Values

| Name | Summary |
|---|---|
| **ListOfIds** |  |
| **LeastRecentlyAccessed** |  |
| **MostRecentlyAccessed** |  |
| **TopSitePages** |  |
## ResponseStatus Enum

Namespace: Microsoft.SharePoint.SiteManager



### Values

| Name | Summary |
|---|---|
| **Success** |  |
| **Fail** |  |
## OperationType Enum

Namespace: Microsoft.SharePoint.SmartCache



### Values

| Name | Summary |
|---|---|
| **Update** |  |
| **Add** |  |
| **Remove** |  |
## SmartCacheItem Class

Namespace: Microsoft.SharePoint.SmartCache

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **accessUrl** | string |  |
| **containerTitle** | string |  |
| **contentClass** | string |  |
| **isDefaultDocumentLibrary** | bool |  |
| **isTeamsChannelSite** | bool |  |
| **isTeamsConnectedSite** | bool |  |
| **lastAccessDateTime** | DateTime |  |
| **listId** | Guid |  |
| **listItemId** | int |  |
| **operation** | [OperationType](#operationtype-enum) |  |
| **pinOrder** | long |  |
| **properties** | string |  |
| **siteAcronym** | string |  |
| **siteColor** | string |  |
| **siteId** | Guid |  |
| **siteLogoUrl** | string |  |
| **spoId** | string |  |
| **title** | string |  |
| **uniqueId** | Guid |  |
| **webId** | Guid |  |
| **webUrl** | string |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **SmartCacheItem(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SmartCacheItemPropertyNames Class

Namespace: Microsoft.SharePoint.SmartCache



### Fields

| Name | Type | Summary |
|---|---|---|
| **accessUrl** | string |  |
| **containerTitle** | string |  |
| **contentClass** | string |  |
| **isDefaultDocumentLibrary** | string |  |
| **isTeamsChannelSite** | string |  |
| **isTeamsConnectedSite** | string |  |
| **lastAccessDateTime** | string |  |
| **listId** | string |  |
| **listItemId** | string |  |
| **operation** | string |  |
| **pinOrder** | string |  |
| **properties** | string |  |
| **siteAcronym** | string |  |
| **siteColor** | string |  |
| **siteId** | string |  |
| **siteLogoUrl** | string |  |
| **spoId** | string |  |
| **title** | string |  |
| **uniqueId** | string |  |
| **webId** | string |  |
| **webUrl** | string |  |
## SPStartUtilitiesProxy Class

Namespace: Microsoft.SharePoint.SPStart



### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetSerializedSPStartContext(ClientRuntimeContext context, string mySiteUrl)** | ClientResult<string> |  |
## TenantCdnUrl Class

Namespace: Microsoft.SharePoint.TenantCdn

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CdnUrl** | string |  |
| **ExpirationTimeUtc** | DateTime |  |
| **IsCdnUrlAvailable** | bool |  |
| **ItemUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SiteScriptStore Enum

Namespace: Microsoft.SharePoint.Utilities.WebTemplateExtensions



### Values

| Name | Summary |
|---|---|
| **Tenant** |  |
| **OutOfBox** |  |
| **Prefab** |  |
## ModuleLink Class

Namespace: Microsoft.SharePoint.WebControls

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ModuleLink(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetResourceManifestInformation(ClientRuntimeContext context, [Web](#web-class) web, string manifestName)** | [ResourceManifestInformation](#resourcemanifestinformation-class) |  |
## ResourceManifestInformation Class

Namespace: Microsoft.SharePoint.WebControls

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **RequireJsScriptBlock** | string |  |
| **ScenarioMapping** | IDictionary<string, string> |  |
| **Context** | ClientRuntimeContext |  |
| **Tag** | Object |  |
| **Path** | ObjectPath |  |
| **ObjectVersion** | string |  |
| **ObjectData** | ClientObjectData |  |
| **Query** | ClientQueryInternal |  |
| **ParentCollection** | ClientObjectCollection |  |
| **ServerObjectIsNull** | bool? |  |
| **TypedObject** | ClientObject |  |
### Constructors

| Name | Summary |
|---|---|
| **ResourceManifestInformation(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ResourceManifestInformationPropertyNames Class

Namespace: Microsoft.SharePoint.WebControls



### Fields

| Name | Type | Summary |
|---|---|---|
| **RequireJsScriptBlock** | string |  |
| **ScenarioMapping** | string |  |
