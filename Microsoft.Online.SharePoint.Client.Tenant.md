# Microsoft.Online.SharePoint.Client.Tenant v16.1.0.0 API documentation

Created by [mddox](https://github.com/loxsmoke/mddox) on 2026-12-07

## All types

|   |   |   |
|---|---|---|
| [ScriptTypeFactory Class](#scripttypefactory-class) | [ConnectionStatus Enum](#connectionstatus-enum) | [CredentialsType Enum](#credentialstype-enum) |
| [DeviceActionId Enum](#deviceactionid-enum) | [DeviceStatus Enum](#devicestatus-enum) | [EPerfBottleneck Enum](#eperfbottleneck-enum) |
| [MigrationTaskStatus Enum](#migrationtaskstatus-enum) | [ScheduleType Enum](#scheduletype-enum) | [SourceType Enum](#sourcetype-enum) |
| [StorageActionId Enum](#storageactionid-enum) | [TaskActionId Enum](#taskactionid-enum) | [TaskErrorCode Enum](#taskerrorcode-enum) |
| [TaskFailure Enum](#taskfailure-enum) | [TaskManagementStatus Enum](#taskmanagementstatus-enum) | [LogExport Class](#logexport-class) |
| [LogFileInfo Class](#logfileinfo-class) | [LogFileInfoPropertyNames Class](#logfileinfopropertynames-class) | [DDIAdapter Class](#ddiadapter-class) |
| [AppErrorEntry Class](#apperrorentry-class) | [AppErrorEntryPropertyNames Class](#apperrorentrypropertynames-class) | [AppErrorType Enum](#apperrortype-enum) |
| [AppInfo Class](#appinfo-class) | [AppInfoPropertyNames Class](#appinfopropertynames-class) | [AppSource Enum](#appsource-enum) |
| [AppViewsPolicy Enum](#appviewspolicy-enum) | [AzureSubscriptionState Enum](#azuresubscriptionstate-enum) | [columnsInfo Class](#columnsinfo-class) |
| [CompanyWideSharingLinksPolicy Enum](#companywidesharinglinkspolicy-enum) | [CreatePolicyRequest Class](#createpolicyrequest-class) | [CustomCdnSiteCollectionAppInfo Class](#customcdnsitecollectionappinfo-class) |
| [CustomCdnSiteCollectionAppInfoPropertyNames Class](#customcdnsitecollectionappinfopropertynames-class) | [CustomCdnTenantAppInfo Class](#customcdntenantappinfo-class) | [CustomCdnTenantAppInfoPropertyNames Class](#customcdntenantappinfopropertynames-class) |
| [DataCollectionStatus Enum](#datacollectionstatus-enum) | [DeletedSiteProperties Class](#deletedsiteproperties-class) | [DeletedSitePropertiesPropertyNames Class](#deletedsitepropertiespropertynames-class) |
| [DenyAddAndCustomizePagesStatus Enum](#denyaddandcustomizepagesstatus-enum) | [DetailedEEEURecipientsType Enum](#detailedeeeurecipientstype-enum) | [EEEUType Enum](#eeeutype-enum) |
| [ErrorFacet Class](#errorfacet-class) | [EsignatureThirdPartyProvidersInfo Class](#esignaturethirdpartyprovidersinfo-class) | [FeatureEnabledInContentCenter Enum](#featureenabledincontentcenter-enum) |
| [FileSensitivityLabelInfo Class](#filesensitivitylabelinfo-class) | [FileSensitivityLabelInfoPropertyNames Class](#filesensitivitylabelinfopropertynames-class) | [FlowsPolicy Enum](#flowspolicy-enum) |
| [GroupInfo Class](#groupinfo-class) | [HubSitePermission Class](#hubsitepermission-class) | [HubSiteProperties Class](#hubsiteproperties-class) |
| [HubSitePropertiesPropertyNames Class](#hubsitepropertiespropertynames-class) | [ISPOPortalLaunchValidator Interface](#ispoportallaunchvalidator-interface) | [KnowledgeAgentFeatureScopeValue Enum](#knowledgeagentfeaturescopevalue-enum) |
| [MonthlyUsage Class](#monthlyusage-class) | [NullableBoolean Enum](#nullableboolean-enum) | [ObjectCharacterRecognitionMode Enum](#objectcharacterrecognitionmode-enum) |
| [OdbMigrationStatus Enum](#odbmigrationstatus-enum) | [OptInReportEntityEnum Enum](#optinreportentityenum-enum) | [OptInReportEntityType Enum](#optinreportentitytype-enum) |
| [PersonalSiteFilter Enum](#personalsitefilter-enum) | [PowerAppsEnvironment Class](#powerappsenvironment-class) | [PowerAppsEnvironmentContext Class](#powerappsenvironmentcontext-class) |
| [PrivacyEnum Enum](#privacyenum-enum) | [PWAEnabledStatus Enum](#pwaenabledstatus-enum) | [RecentAdminActionReportPayload Class](#recentadminactionreportpayload-class) |
| [ReportEntityEnum Enum](#reportentityenum-enum) | [ReportEntityType Enum](#reportentitytype-enum) | [ReportStatus Enum](#reportstatus-enum) |
| [ReportTypeEnum Enum](#reporttypeenum-enum) | [RestrictedSearchMode Enum](#restrictedsearchmode-enum) | [RestrictedToRegion Enum](#restrictedtoregion-enum) |
| [SandboxedCodeActivationCapabilities Enum](#sandboxedcodeactivationcapabilities-enum) | [SecondaryAdministratorsFieldsData Class](#secondaryadministratorsfieldsdata-class) | [SecondaryAdministratorsInfo Class](#secondaryadministratorsinfo-class) |
| [SelectedSitesListOperations Enum](#selectedsiteslistoperations-enum) | [SettingDataProperty Class](#settingdataproperty-class) | [SharePointEmbeddedClientLogProperties Class](#sharepointembeddedclientlogproperties-class) |
| [SharePointEmbeddedClientLogType Enum](#sharepointembeddedclientlogtype-enum) | [SharePointEmbeddedClientOperation Enum](#sharepointembeddedclientoperation-enum) | [SharePointEmbeddedClientOperationStatus Enum](#sharepointembeddedclientoperationstatus-enum) |
| [SharePointTenantSettingCategory Enum](#sharepointtenantsettingcategory-enum) | [SharingType Enum](#sharingtype-enum) | [SharingTypeLegacy Enum](#sharingtypelegacy-enum) |
| [SiteAccessReportEntityEnum Enum](#siteaccessreportentityenum-enum) | [SiteAdministratorsFieldsData Class](#siteadministratorsfieldsdata-class) | [SiteAdministratorsInfo Class](#siteadministratorsinfo-class) |
| [SiteCreationProperties Class](#sitecreationproperties-class) | [SiteInfoForSitePicker Class](#siteinfoforsitepicker-class) | [SiteProperties Class](#siteproperties-class) |
| [SitePropertiesPropertyNames Class](#sitepropertiespropertynames-class) | [SiteRenameStatesInTenantRename Enum](#siterenamestatesintenantrename-enum) | [SiteReviewStatus Enum](#sitereviewstatus-enum) |
| [SiteUserGroupInfo Class](#siteusergroupinfo-class) | [SiteUserGroupsData Class](#siteusergroupsdata-class) | [SiteUserInfoVisibilityPolicyValue Enum](#siteuserinfovisibilitypolicyvalue-enum) |
| [SPAuditDataCollectionResponse Class](#spauditdatacollectionresponse-class) | [SPContainerApplicationProperties Class](#spcontainerapplicationproperties-class) | [SPContainerArchiveStatusFilterProperties Enum](#spcontainerarchivestatusfilterproperties-enum) |
| [SPContainerCollection Class](#spcontainercollection-class) | [SPContainerCreationDateFilterBeforeDays Enum](#spcontainercreationdatefilterbeforedays-enum) | [SPContainerFilterOrder Class](#spcontainerfilterorder-class) |
| [SPContainerFilterProperties Enum](#spcontainerfilterproperties-enum) | [SPContainerOwnersFilterOwnerByCount Enum](#spcontainerownersfilterownerbycount-enum) | [SPContainerOwnershipTypeFilterProperties Enum](#spcontainerownershiptypefilterproperties-enum) |
| [SPContainerProperties Class](#spcontainerproperties-class) | [SPContainerSearchParameters Class](#spcontainersearchparameters-class) | [SPContainerSortOrder Class](#spcontainersortorder-class) |
| [SPContainerSortProperties Enum](#spcontainersortproperties-enum) | [SPContainerTypeBillingClassification Enum](#spcontainertypebillingclassification-enum) | [SPContainerTypeBillingProperties Class](#spcontainertypebillingproperties-class) |
| [SPContainerTypeConfigurationProperties Class](#spcontainertypeconfigurationproperties-class) | [SPContainerTypeProperties Class](#spcontainertypeproperties-class) | [SPContainerTypeStatus Class](#spcontainertypestatus-class) |
| [SPContainerTypeTenantType Enum](#spcontainertypetenanttype-enum) | [SPDataGovernanceClientException Class](#spdatagovernanceclientexception-class) | [SPDataGovernanceInsightCreateParameters Class](#spdatagovernanceinsightcreateparameters-class) |
| [SPDataGovernanceInsightExportedReport Class](#spdatagovernanceinsightexportedreport-class) | [SPDataGovernanceInsightMetadata Class](#spdatagovernanceinsightmetadata-class) | [SPDataGovernanceInsightQueryParameters Class](#spdatagovernanceinsightqueryparameters-class) |
| [SPDataGovernanceInsightResponse Class](#spdatagovernanceinsightresponse-class) | [SPDataGovernanceInsightRestApiClient Class](#spdatagovernanceinsightrestapiclient-class) | [SPDataGovernanceOptInParameters Class](#spdatagovernanceoptinparameters-class) |
| [SPDataGovernanceRestApiClientBase Class](#spdatagovernancerestapiclientbase-class) | [SPDataGovernanceSARRestApiClient Class](#spdatagovernancesarrestapiclient-class) | [SPDataGovernanceSARStartSiteReviewResponse Class](#spdatagovernancesarstartsitereviewresponse-class) |
| [SPDataGovernanceSiteReviewsResponse Class](#spdatagovernancesitereviewsresponse-class) | [SPDeletedContainerProperties Class](#spdeletedcontainerproperties-class) | [SPDeletedContainerTypeProperties Class](#spdeletedcontainertypeproperties-class) |
| [SPOAppBillingProperties Class](#spoappbillingproperties-class) | [SPOContainerQueryParams Class](#spocontainerqueryparams-class) | [SPOContentSecurityPolicyConfiguration Class](#spocontentsecuritypolicyconfiguration-class) |
| [SPOContentSecurityPolicyEntry Class](#spocontentsecuritypolicyentry-class) | [SPOCopilotAgentInsightsCopilotAgentsOnSitesDetails Class](#spocopilotagentinsightscopilotagentsonsitesdetails-class) | [SPOCopilotAgentInsightsReportMetadata Class](#spocopilotagentinsightsreportmetadata-class) |
| [SPOCopilotAgentInsightsRestApiClient Class](#spocopilotagentinsightsrestapiclient-class) | [SPOCopilotAgentInsightsSiteDistribution Class](#spocopilotagentinsightssitedistribution-class) | [SPOCopilotAgentInsightsTopSitesDetails Class](#spocopilotagentinsightstopsitesdetails-class) |
| [SPOCopilotAgentInsightType Enum](#spocopilotagentinsighttype-enum) | [SPOCopilotPromoUsage Class](#spocopilotpromousage-class) | [SPODeletedSitePropertiesEnumerable Class](#spodeletedsitepropertiesenumerable-class) |
| [SPODeletedSitePropertiesEnumerablePropertyNames Class](#spodeletedsitepropertiesenumerablepropertynames-class) | [SPOFileArchivePolicyInfo Class](#spofilearchivepolicyinfo-class) | [SPOFileArchivePolicyReportInfo Class](#spofilearchivepolicyreportinfo-class) |
| [SPOFileArchivePolicySiteInfo Class](#spofilearchivepolicysiteinfo-class) | [SPOFileArchivePolicyState Enum](#spofilearchivepolicystate-enum) | [SPOFileArchivePolicyType Enum](#spofilearchivepolicytype-enum) |
| [SPOFileVersionBatchDeleteJobProgress Class](#spofileversionbatchdeletejobprogress-class) | [SPOFileVersionExpirationReportJobProgress Class](#spofileversionexpirationreportjobprogress-class) | [SPOFileVersionFileTypePolicySettings Class](#spofileversionfiletypepolicysettings-class) |
| [SPOFileVersionPolicySettings Class](#spofileversionpolicysettings-class) | [SPOHubSiteUserRights Enum](#spohubsiteuserrights-enum) | [SPOInsightsReportMetadata Class](#spoinsightsreportmetadata-class) |
| [SPOListParameters Class](#spolistparameters-class) | [SPOM365AgentInsightsM365AgentsOnSitesDetails Class](#spom365agentinsightsm365agentsonsitesdetails-class) | [SPOM365AgentInsightsReportMetadata Class](#spom365agentinsightsreportmetadata-class) |
| [SPOM365AgentInsightsRestApiClient Class](#spom365agentinsightsrestapiclient-class) | [SPOM365AgentInsightsSiteDistributionDetails Class](#spom365agentinsightssitedistributiondetails-class) | [SPOM365AgentInsightsTop20AgentsDetails Class](#spom365agentinsightstop20agentsdetails-class) |
| [SPOM365AgentInsightType Enum](#spom365agentinsighttype-enum) | [SPOMalwareFile Class](#spomalwarefile-class) | [SPOMalwareFileObjectPropertyNames Class](#spomalwarefileobjectpropertynames-class) |
| [SPOMalwareFilePropertyNames Class](#spomalwarefilepropertynames-class) | [SpoOperation Class](#spooperation-class) | [SpoOperationPropertyNames Class](#spooperationpropertynames-class) |
| [SPOPortalLaunchValidationResult Class](#spoportallaunchvalidationresult-class) | [SPOPortalLaunchValidationResultPropertyNames Class](#spoportallaunchvalidationresultpropertynames-class) | [SPOPortalLaunchValidationResultTypes Enum](#spoportallaunchvalidationresulttypes-enum) |
| [SPOPortalLaunchValidator Class](#spoportallaunchvalidator-class) | [SPORestrictedContentDiscoverabilityClient Class](#sporestrictedcontentdiscoverabilityclient-class) | [SPORestrictedContentDiscoverabilitySiteDetails Class](#sporestrictedcontentdiscoverabilitysitedetails-class) |
| [SPORestrictedSiteCreationConfiguration Class](#sporestrictedsitecreationconfiguration-class) | [SPORestrictedSiteCreationConfigurationForApps Class](#sporestrictedsitecreationconfigurationforapps-class) | [SPORestrictedSiteCreationConfigurationForAppsPropertyNames Class](#sporestrictedsitecreationconfigurationforappspropertynames-class) |
| [SPORestrictedSiteCreationConfigurationPropertyNames Class](#sporestrictedsitecreationconfigurationpropertynames-class) | [SPOServicePrioritizationAppRegistration Class](#sposerviceprioritizationappregistration-class) | [SPOServicePrioritizationAppRegistrations Class](#sposerviceprioritizationappregistrations-class) |
| [SPOServicePrioritizationBillingPayload Class](#sposerviceprioritizationbillingpayload-class) | [SPOServicePrioritizationPolicyFromTenantStore Class](#sposerviceprioritizationpolicyfromtenantstore-class) | [SpoSiteLockState Enum](#spositelockstate-enum) |
| [SPOSitePropertiesEnumerable Class](#spositepropertiesenumerable-class) | [SPOSitePropertiesEnumerableFilter Class](#spositepropertiesenumerablefilter-class) | [SPOSitePropertiesEnumerablePropertyNames Class](#spositepropertiesenumerablepropertynames-class) |
| [SPOTenantCdnPolicy Class](#spotenantcdnpolicy-class) | [SPOTenantCdnPolicyPropertyNames Class](#spotenantcdnpolicypropertynames-class) | [SPOTenantCdnPolicyType Enum](#spotenantcdnpolicytype-enum) |
| [SPOTenantCdnType Enum](#spotenantcdntype-enum) | [SPOTenantGroupIdentityMapping Class](#spotenantgroupidentitymapping-class) | [SPOTenantGroupIdentityMappingPropertyNames Class](#spotenantgroupidentitymappingpropertynames-class) |
| [SPOTenantInstance Class](#spotenantinstance-class) | [SPOTenantInstancePropertyNames Class](#spotenantinstancepropertynames-class) | [SPOTenantOdbFeature Class](#spotenantodbfeature-class) |
| [SPOTenantOdbFeaturePropertyNames Class](#spotenantodbfeaturepropertynames-class) | [SPOTenantSiteUserInvitation Class](#spotenantsiteuserinvitation-class) | [SPOTenantSiteUserInvitationPropertyNames Class](#spotenantsiteuserinvitationpropertynames-class) |
| [SPOTenantUserIdentityMapping Class](#spotenantuseridentitymapping-class) | [SPOTenantUserIdentityMappingPropertyNames Class](#spotenantuseridentitymappingpropertynames-class) | [SPOTenantVersionPolicyImpact Class](#spotenantversionpolicyimpact-class) |
| [SPOTenantWebTemplate Class](#spotenantwebtemplate-class) | [SPOTenantWebTemplateCollection Class](#spotenantwebtemplatecollection-class) | [SPOWebAppServicePrincipalPublic Class](#spowebappserviceprincipalpublic-class) |
| [SPSitePage Class](#spsitepage-class) | [SPSitePageCopyJobProgress Class](#spsitepagecopyjobprogress-class) | [SPSyntexApplicationProperties Class](#spsyntexapplicationproperties-class) |
| [SPSyntexManagementUtilities Class](#spsyntexmanagementutilities-class) | [SPSyntexOCRBackfillTrigger Class](#spsyntexocrbackfilltrigger-class) | [SyntexBillingContext Class](#syntexbillingcontext-class) |
| [SyntexCheckManagementAllowedResponse Class](#syntexcheckmanagementallowedresponse-class) | [SyntexConsumptionBillingActivationStatus Enum](#syntexconsumptionbillingactivationstatus-enum) | [SyntexConsumptionBillingEnabledFeatures Enum](#syntexconsumptionbillingenabledfeatures-enum) |
| [SyntexFeatureScopeSettingsValues Class](#syntexfeaturescopesettingsvalues-class) | [SyntexFeatureScopeValue Enum](#syntexfeaturescopevalue-enum) | [SyntexGetModifiedListResponse Class](#syntexgetmodifiedlistresponse-class) |
| [SyntexPowerAppsEnvironmentsContext Class](#syntexpowerappsenvironmentscontext-class) | [SyntexPremiumFeatureSettings Class](#syntexpremiumfeaturesettings-class) | [SyntexSiteSpecificFeatureStatus Enum](#syntexsitespecificfeaturestatus-enum) |
| [TeamsChannelTypeValue Enum](#teamschanneltypevalue-enum) | [TemplateEnum Enum](#templateenum-enum) | [Tenant Class](#tenant-class) |
| [TenantBrowseUserInfoPolicyValue Enum](#tenantbrowseuserinfopolicyvalue-enum) | [TenantFontPackage Class](#tenantfontpackage-class) | [TenantFontPackageCreationParameters Class](#tenantfontpackagecreationparameters-class) |
| [TenantFontPackagePropertyNames Class](#tenantfontpackagepropertynames-class) | [TenantListDesign Class](#tenantlistdesign-class) | [TenantListDesignColor Enum](#tenantlistdesigncolor-enum) |
| [TenantListDesignCreationInfo Class](#tenantlistdesigncreationinfo-class) | [TenantListDesignIcon Enum](#tenantlistdesignicon-enum) | [TenantListDesignPropertyNames Class](#tenantlistdesignpropertynames-class) |
| [TenantLog Class](#tenantlog-class) | [TenantLogEntry Class](#tenantlogentry-class) | [TenantLogEntryPropertyNames Class](#tenantlogentrypropertynames-class) |
| [TenantLogPropertyNames Class](#tenantlogpropertynames-class) | [TenantObjectPropertyNames Class](#tenantobjectpropertynames-class) | [TenantOutOfBoxSiteTemplateSettings Class](#tenantoutofboxsitetemplatesettings-class) |
| [TenantPropertyNames Class](#tenantpropertynames-class) | [TenantSiteDesign Class](#tenantsitedesign-class) | [TenantSiteDesignCreationInfo Class](#tenantsitedesigncreationinfo-class) |
| [TenantSiteDesignPrincipal Class](#tenantsitedesignprincipal-class) | [TenantSiteDesignPrincipalPropertyNames Class](#tenantsitedesignprincipalpropertynames-class) | [TenantSiteDesignPrincipalRights Enum](#tenantsitedesignprincipalrights-enum) |
| [TenantSiteDesignPropertyNames Class](#tenantsitedesignpropertynames-class) | [TenantSiteDesignRun Class](#tenantsitedesignrun-class) | [TenantSiteDesignRunPropertyNames Class](#tenantsitedesignrunpropertynames-class) |
| [TenantSiteDesignTask Class](#tenantsitedesigntask-class) | [TenantSiteDesignTaskPropertyNames Class](#tenantsitedesigntaskpropertynames-class) | [TenantSiteScript Class](#tenantsitescript-class) |
| [TenantSiteScriptActionOutcome Enum](#tenantsitescriptactionoutcome-enum) | [TenantSiteScriptActionResult Class](#tenantsitescriptactionresult-class) | [TenantSiteScriptActionResultPropertyNames Class](#tenantsitescriptactionresultpropertynames-class) |
| [TenantSiteScriptActionStatus Class](#tenantsitescriptactionstatus-class) | [TenantSiteScriptActionStatusPropertyNames Class](#tenantsitescriptactionstatuspropertynames-class) | [TenantSiteScriptCreationInfo Class](#tenantsitescriptcreationinfo-class) |
| [TenantSiteScriptPropertyNames Class](#tenantsitescriptpropertynames-class) | [TenantSiteScriptSerializationInfo Class](#tenantsitescriptserializationinfo-class) | [TenantSiteScriptSerializationResult Class](#tenantsitescriptserializationresult-class) |
| [TenantTemplateDesignType Enum](#tenanttemplatedesigntype-enum) | [UpdateGroupSitePropertiesParameters Class](#updategroupsitepropertiesparameters-class) | [UserInfo Class](#userinfo-class) |
| [UserMigrationProperties Class](#usermigrationproperties-class) | [UserMigrationPropertiesEnumerable Class](#usermigrationpropertiesenumerable-class) | [UserMigrationPropertiesEnumerableFilter Class](#usermigrationpropertiesenumerablefilter-class) |
| [UserMigrationPropertiesEnumerablePropertyNames Class](#usermigrationpropertiesenumerablepropertynames-class) | [UserMigrationPropertiesPropertyNames Class](#usermigrationpropertiespropertynames-class) | [WorkloadEnum Enum](#workloadenum-enum) |
| [SPO3rdPartyAADPermissionGrant Class](#spo3rdpartyaadpermissiongrant-class) | [SPO3rdPartyAADPermissionGrantManager Class](#spo3rdpartyaadpermissiongrantmanager-class) | [SPO3rdPartyAADPermissionGrantPropertyNames Class](#spo3rdpartyaadpermissiongrantpropertynames-class) |
| [SPOWebAppServicePrincipal Class](#spowebappserviceprincipal-class) | [SPOWebAppServicePrincipalObjectPropertyNames Class](#spowebappserviceprincipalobjectpropertynames-class) | [SPOWebAppServicePrincipalPermissionGrant Class](#spowebappserviceprincipalpermissiongrant-class) |
| [SPOWebAppServicePrincipalPermissionGrantCollection Class](#spowebappserviceprincipalpermissiongrantcollection-class) | [SPOWebAppServicePrincipalPermissionGrantPropertyNames Class](#spowebappserviceprincipalpermissiongrantpropertynames-class) | [SPOWebAppServicePrincipalPermissionRequest Class](#spowebappserviceprincipalpermissionrequest-class) |
| [SPOWebAppServicePrincipalPermissionRequestCollection Class](#spowebappserviceprincipalpermissionrequestcollection-class) | [SPOWebAppServicePrincipalPermissionRequestPropertyNames Class](#spowebappserviceprincipalpermissionrequestpropertynames-class) | [SPOWebAppServicePrincipalPropertyNames Class](#spowebappserviceprincipalpropertynames-class) |
| [BlockDownloadLinksFileTypes Enum](#blockdownloadlinksfiletypes-enum) | [ExternalUser Class](#externaluser-class) | [ExternalUserCollection Class](#externalusercollection-class) |
| [ExternalUserPropertyNames Class](#externaluserpropertynames-class) | [GetExternalUsersResults Class](#getexternalusersresults-class) | [GetExternalUsersResultsObjectPropertyNames Class](#getexternalusersresultsobjectpropertynames-class) |
| [GetExternalUsersResultsPropertyNames Class](#getexternalusersresultspropertynames-class) | [GroupCreationParams Class](#groupcreationparams-class) | [GroupCreationParamsPropertyNames Class](#groupcreationparamspropertynames-class) |
| [ImageTaggingChoice Enum](#imagetaggingchoice-enum) | [ImportProfilePropertiesJobError Enum](#importprofilepropertiesjoberror-enum) | [ImportProfilePropertiesJobInfo Class](#importprofilepropertiesjobinfo-class) |
| [ImportProfilePropertiesJobInfoPropertyNames Class](#importprofilepropertiesjobinfopropertynames-class) | [ImportProfilePropertiesJobState Enum](#importprofilepropertiesjobstate-enum) | [ImportProfilePropertiesJobStatusCollection Class](#importprofilepropertiesjobstatuscollection-class) |
| [ImportProfilePropertiesUserIdType Enum](#importprofilepropertiesuseridtype-enum) | [MediaTranscriptionAutomaticFeaturesPolicyType Enum](#mediatranscriptionautomaticfeaturespolicytype-enum) | [MediaTranscriptionPolicyType Enum](#mediatranscriptionpolicytype-enum) |
| [Office365Tenant Class](#office365tenant-class) | [Office365TenantPropertyNames Class](#office365tenantpropertynames-class) | [RemoveExternalUsersResults Class](#removeexternalusersresults-class) |
| [RemoveExternalUsersResultsPropertyNames Class](#removeexternalusersresultspropertynames-class) | [SensitiveByDefaultState Enum](#sensitivebydefaultstate-enum) | [SharingCapabilities Enum](#sharingcapabilities-enum) |
| [SharingDomainRestrictionModes Enum](#sharingdomainrestrictionmodes-enum) | [SharingLinkType Enum](#sharinglinktype-enum) | [SharingPermissionType Enum](#sharingpermissiontype-enum) |
| [SharingRole Enum](#sharingrole-enum) | [SortOrder Enum](#sortorder-enum) | [SpecialCharactersState Enum](#specialcharactersstate-enum) |
| [SPOAuthenticationContextPolicyAccessType Enum](#spoauthenticationcontextpolicyaccesstype-enum) | [SPOConditionalAccessPolicyType Enum](#spoconditionalaccesspolicytype-enum) | [SPOLimitedAccessFileType Enum](#spolimitedaccessfiletype-enum) |
| [SPOTlsTokenBindingPolicyValue Enum](#spotlstokenbindingpolicyvalue-enum) | [SPOUserSessionRevocationResult Class](#spousersessionrevocationresult-class) | [SPOUserSessionRevocationResultPropertyNames Class](#spousersessionrevocationresultpropertynames-class) |
| [SPOUserSessionRevocationState Enum](#spousersessionrevocationstate-enum) | [StreamLaunchConfigValues Enum](#streamlaunchconfigvalues-enum) | [ThemeProperties Class](#themeproperties-class) |
| [ThemePropertiesPropertyNames Class](#themepropertiespropertynames-class) | [Workflows2013State Enum](#workflows2013state-enum) |   |
## ScriptTypeFactory Class

Namespace: Microsoft.Online.SharePoint.Client.TenantAdmin



### Methods

| Name | Returns | Summary |
|---|---|---|
| **CreateObjectFromScriptType(string scriptType, ClientRuntimeContext context)** | IFromJson |  |
## ConnectionStatus Enum

Namespace: Microsoft.Online.SharePoint.MigrationCenter.Common



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Connected** |  |
| **Disconnected** |  |
## CredentialsType Enum

Namespace: Microsoft.Online.SharePoint.MigrationCenter.Common



### Values

| Name | Summary |
|---|---|
| **Source** |  |
| **Target** |  |
## DeviceActionId Enum

Namespace: Microsoft.Online.SharePoint.MigrationCenter.Common



### Values

| Name | Summary |
|---|---|
| **UpdateDeviceInfo** |  |
| **EnableDevice** |  |
| **DisableDevice** |  |
| **UpdateStatus** |  |
| **Heartbeat** |  |
| **Disconnecting** |  |
| **DeleteDevice** |  |
| **UpdateWorkingFolder** |  |
| **ValidateWorkingFolder** |  |
| **Debug** |  |
## DeviceStatus Enum

Namespace: Microsoft.Online.SharePoint.MigrationCenter.Common



### Values

| Name | Summary |
|---|---|
| **Ready** |  |
| **Assigned** |  |
| **Working** |  |
| **Upgrading** |  |
| **Disabling** |  |
| **Disabled** |  |
| **Enabling** |  |
| **Disconnected** |  |
| **NotAccessible** |  |
## EPerfBottleneck Enum

Namespace: Microsoft.Online.SharePoint.MigrationCenter.Common



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Packing** |  |
| **Packing_SourceReading** |  |
| **Packing_DiskWriting** |  |
| **Uploading** |  |
| **SPOProcessing** |  |
## MigrationTaskStatus Enum

Namespace: Microsoft.Online.SharePoint.MigrationCenter.Common



### Values

| Name | Summary |
|---|---|
| **NoInit** |  |
| **Inited** |  |
| **Scanning** |  |
| **ScanDone** |  |
| **InProgress** |  |
| **Suspended** |  |
| **Pause** |  |
| **Completed** |  |
## ScheduleType Enum

Namespace: Microsoft.Online.SharePoint.MigrationCenter.Common



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **RunOnce** |  |
| **Daily** |  |
| **Weekly** |  |
| **Monthly** |  |
## SourceType Enum

Namespace: Microsoft.Online.SharePoint.MigrationCenter.Common



### Values

| Name | Summary |
|---|---|
| **FileShare** |  |
| **SharePoint** |  |
## StorageActionId Enum

Namespace: Microsoft.Online.SharePoint.MigrationCenter.Common



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Update** |  |
| **Upgrade** |  |
| **Debug** |  |
## TaskActionId Enum

Namespace: Microsoft.Online.SharePoint.MigrationCenter.Common



### Values

| Name | Summary |
|---|---|
| **UpdateTaskInfo** |  |
| **PauseTask** |  |
| **ResumeTask** |  |
| **CancelTask** |  |
| **RerunTask** |  |
| **UpdateStatus** |  |
| **AssignTask** |  |
| **DeleteTask** |  |
| **AddTask** |  |
| **Debug** |  |
## TaskErrorCode Enum

Namespace: Microsoft.Online.SharePoint.MigrationCenter.Common



### Values

| Name | Summary |
|---|---|
| **NoError** |  |
| **UnknownError** |  |
| **NoResponse** |  |
| **SourceCredentialsNotFound** |  |
| **SourceCredentialsInvalid** |  |
| **TargetCredentialsNotFound** |  |
| **TargetCredentialsInvalid** |  |
| **InvalidDecryptionKey** |  |
## TaskFailure Enum

Namespace: Microsoft.Online.SharePoint.MigrationCenter.Common



### Values

| Name | Summary |
|---|---|
| **NoFailure** |  |
| **FailedToStartTask** |  |
| **FailedToPauseTask** |  |
| **FailedToResumeTask** |  |
| **FailedToCancelTask** |  |
| **FailedRunningTask** |  |
| **FailedToUploadReport** |  |
## TaskManagementStatus Enum

Namespace: Microsoft.Online.SharePoint.MigrationCenter.Common



### Values

| Name | Summary |
|---|---|
| **Waiting** |  |
| **Assigned** |  |
| **Running** |  |
| **Pausing** |  |
| **Paused** |  |
| **Resuming** |  |
| **Cancelling** |  |
| **Completed** |  |
| **Failed** |  |
| **Scheduled** |  |
## LogExport Class

Namespace: Microsoft.Online.SharePoint.SPLogger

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
| **LogExport(ClientRuntimeContext context)** |  |
| **LogExport(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetFiles(string partitionId, string logType)** | ClientObjectList<[LogFileInfo](#logfileinfo-class)> |  |
| **GetLogTypes()** | ClientArrayResult<string> |  |
| **GetPartitions(string logType)** | ClientArrayResult<string> |  |
## LogFileInfo Class

Namespace: Microsoft.Online.SharePoint.SPLogger

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AlternateUrl** | string |  |
| **DecryptionIV** | byte[] |  |
| **DecryptionKey** | byte[] |  |
| **Exception** | string |  |
| **FileName** | string |  |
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
| **LogFileInfo(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## LogFileInfoPropertyNames Class

Namespace: Microsoft.Online.SharePoint.SPLogger



### Fields

| Name | Type | Summary |
|---|---|---|
| **AlternateUrl** | string |  |
| **DecryptionIV** | string |  |
| **DecryptionKey** | string |  |
| **Exception** | string |  |
| **FileName** | string |  |
| **Url** | string |  |
## DDIAdapter Class

Namespace: Microsoft.Online.SharePoint.TenantAdmin.MiddleTier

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
| **DDIAdapter(ClientRuntimeContext context)** |  |
| **DDIAdapter(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetList(string schema, string workflow, Stream stream)** | ClientResult<string> |  |
| **GetObject(string schema, string workflow, Stream stream)** | ClientResult<string> |  |
| **MultiObjectExecute(string schema, string workflow, Stream stream)** | ClientResult<string> |  |
| **NewObject(string schema, string workflow, Stream stream)** | ClientResult<string> |  |
| **RemoveObjects(string schema, string workflow, Stream stream)** | ClientResult<string> |  |
| **SetObject(string schema, string workflow, Stream stream)** | ClientResult<string> |  |
## AppErrorEntry Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CorrelationId** | Guid |  |
| **ErrorMessage** | string |  |
| **ErrorType** | [AppErrorType](#apperrortype-enum) |  |
| **InstanceUrl** | string |  |
| **ProductId** | Guid |  |
| **TimeStampInUTC** | DateTime |  |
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
| **AppErrorEntry(ClientRuntimeContext context)** |  |
| **AppErrorEntry(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## AppErrorEntryPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **CorrelationId** | string |  |
| **ErrorMessage** | string |  |
| **ErrorType** | string |  |
| **InstanceUrl** | string |  |
| **ProductId** | string |  |
| **TimeStampInUTC** | string |  |
## AppErrorType Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **InstallError** |  |
| **UpgradeError** |  |
| **RuntimeError** |  |
## AppInfo Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Name** | string |  |
| **ProductId** | Guid |  |
| **Source** | [AppSource](#appsource-enum) |  |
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
| **AppInfo(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## AppInfoPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **Name** | string |  |
| **ProductId** | string |  |
| **Source** | string |  |
## AppSource Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **CorporateGallery** |  |
| **MarketPlace** |  |
## AppViewsPolicy Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Disabled** |  |
| **NotDisabled** |  |
## AzureSubscriptionState Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Active** |  |
| **Deleted** |  |
| **Disabled** |  |
| **Expired** |  |
| **PastDue** |  |
| **Warned** |  |
## columnsInfo Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **columnName** | string |  |
| **viewFieldName** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CompanyWideSharingLinksPolicy Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Disabled** |  |
| **NotDisabled** |  |
## CreatePolicyRequest Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **isPreviewRun** | bool |  |
| **policyCustomName** | string |  |
| **policyDefinitionDetails** | string |  |
| **policyDescription** | string |  |
| **policyFrequencyUnit** | PolicyFrequencyUnits |  |
| **policyFrequencyValue** | int |  |
| **policyId** | Guid |  |
| **policyTags** | string |  |
| **policyTemplate** | PolicyTemplate |  |
| **policyType** | PolicyTypes |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## CustomCdnSiteCollectionAppInfo Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AppInstallationId** | Guid |  |
| **ProductId** | Guid |  |
| **SiteId** | Guid |  |
| **SiteUrl** | string |  |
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
| **CustomCdnSiteCollectionAppInfo(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## CustomCdnSiteCollectionAppInfoPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **AppInstallationId** | string |  |
| **ProductId** | string |  |
| **SiteId** | string |  |
| **SiteUrl** | string |  |
| **Title** | string |  |
## CustomCdnTenantAppInfo Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ProductId** | Guid |  |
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
| **CustomCdnTenantAppInfo(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## CustomCdnTenantAppInfoPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **ProductId** | string |  |
| **Title** | string |  |
## DataCollectionStatus Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **NotStarted** |  |
| **Paused** |  |
| **InProgress** |  |
| **Triggered** |  |
## DeletedSiteProperties Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ArchiveStatus** | string |  |
| **DaysRemaining** | int |  |
| **DeletionTime** | DateTime |  |
| **SiteId** | Guid |  |
| **Status** | string |  |
| **StorageMaximumLevel** | long |  |
| **Url** | string |  |
| **UserCodeMaximumLevel** | double |  |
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
| **DeletedSiteProperties(ClientRuntimeContext context, string url)** |  |
| **DeletedSiteProperties(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## DeletedSitePropertiesPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **ArchiveStatus** | string |  |
| **DaysRemaining** | string |  |
| **DeletionTime** | string |  |
| **SiteId** | string |  |
| **Status** | string |  |
| **StorageMaximumLevel** | string |  |
| **Url** | string |  |
| **UserCodeMaximumLevel** | string |  |
## DenyAddAndCustomizePagesStatus Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Disabled** |  |
| **Enabled** |  |
## DetailedEEEURecipientsType Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **EveryoneExceptExternalUsers** |  |
| **Everyone** |  |
## EEEUType Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **SPGroups** |  |
| **FilesAndFolders** |  |
## ErrorFacet Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Code** | string |  |
| **Message** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## EsignatureThirdPartyProvidersInfo Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **IsEnabled** | bool |  |
| **ProviderName** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## FeatureEnabledInContentCenter Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **Enabled** |  |
| **Disabled** |  |
## FileSensitivityLabelInfo Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DisplayName** | string |  |
| **LabelId** | string |  |
| **ParentLabelId** | string |  |
| **ProtectionEnabled** | bool |  |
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
| **FileSensitivityLabelInfo(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## FileSensitivityLabelInfoPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **DisplayName** | string |  |
| **LabelId** | string |  |
| **ParentLabelId** | string |  |
| **ProtectionEnabled** | string |  |
## FlowsPolicy Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Disabled** |  |
| **NotDisabled** |  |
## GroupInfo Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **GroupStatusInAAD** | int |  |
| **SiteUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## HubSitePermission Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DisplayName** | string |  |
| **PrincipalName** | string |  |
| **Rights** | [SPOHubSiteUserRights](#spohubsiteuserrights-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## HubSiteProperties Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Description** | string |  |
| **EnablePermissionsSync** | bool |  |
| **HideNameInNavigation** | bool |  |
| **ID** | Guid |  |
| **LogoUrl** | string |  |
| **ParentHubSiteId** | Guid |  |
| **Permissions** | IList<[HubSitePermission](#hubsitepermission-class)> |  |
| **RequiresJoinApproval** | bool |  |
| **SiteDesignId** | Guid |  |
| **SiteId** | Guid |  |
| **SiteUrl** | string |  |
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
| **HubSiteProperties(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Update()** | void |  |
## HubSitePropertiesPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **Description** | string |  |
| **EnablePermissionsSync** | string |  |
| **HideNameInNavigation** | string |  |
| **ID** | string |  |
| **LogoUrl** | string |  |
| **ParentHubSiteId** | string |  |
| **Permissions** | string |  |
| **RequiresJoinApproval** | string |  |
| **SiteDesignId** | string |  |
| **SiteId** | string |  |
| **SiteUrl** | string |  |
| **Title** | string |  |
## ISPOPortalLaunchValidator Interface

Namespace: Microsoft.Online.SharePoint.TenantAdministration



## KnowledgeAgentFeatureScopeValue Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **NoSites** |  |
| **AllSites** |  |
| **ExcludeSelectedSites** |  |
| **IncludeSelectedSites** |  |
## MonthlyUsage Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CreatedDate** | string |  |
| **PromotionGranted** | int |  |
| **PromotionRemaining** | int |  |
| **PromotionUsed** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## NullableBoolean Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **NULL** |  |
| **TRUE** |  |
| **FALSE** |  |
## ObjectCharacterRecognitionMode Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **Disabled** |  |
| **InclusionList** |  |
| **ExclusionList** |  |
## OdbMigrationStatus Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **NotStarted** |  |
| **InProgress** |  |
| **Completed** |  |
| **Failed** |  |
| **Invalid** |  |
## OptInReportEntityEnum Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **SharingLinksAnyone** |  |
| **SharingLinksPeopleInYourOrg** |  |
| **SharingLinksGuests** |  |
| **EveryoneExceptExternalUsersAtSite** |  |
| **EveryoneExceptExternalUsersForItems** |  |
| **CopilotAppInsights** |  |
| **M365AgentInsights** |  |
| **AppInsights** |  |
## OptInReportEntityType Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **SharingLink** |  |
| **EEEU** |  |
| **CopilotAppInsights** |  |
| **CopilotInsights** |  |
| **CustomGroup** |  |
| **M365AgentInsights** |  |
| **AppInsights** |  |
## PersonalSiteFilter Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **UseServerDefault** |  |
| **Include** |  |
| **Exclude** |  |
## PowerAppsEnvironment Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## PowerAppsEnvironmentContext Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DataverseInstanceUrl** | string |  |
| **DisplayName** | string |  |
| **IsTestEnvironment** | bool |  |
| **LastGetEnvironmentError** | string |  |
| **Name** | string |  |
| **UpdatedUTC** | DateTime |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## PrivacyEnum Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **All** |  |
| **Private** |  |
| **Public** |  |
## PWAEnabledStatus Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Disabled** |  |
| **Enabled** |  |
## RecentAdminActionReportPayload Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **actions** | string |  |
| **name** | string |  |
| **queryEndDate** | DateTime |  |
| **queryStartDate** | DateTime |  |
| **reportType** | ChangeHistoryReportType |  |
| **sites** | string |  |
| **users** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## ReportEntityEnum Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **SharingLinks_Anyone** |  |
| **SharingLinks_PeopleInYourOrg** |  |
| **SharingLinks_Guests** |  |
| **SensitivityLabelForFiles** |  |
| **EveryoneExceptExternalUsersAtSite** |  |
| **EveryoneExceptExternalUsersForItems** |  |
| **PermissionedUsers** |  |
| **PermissionsReport** |  |
| **EveryoneExceptExternalUsers** |  |
| **Everyone** |  |
## ReportEntityType Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **SharingLink** |  |
| **Label** |  |
| **EEEU** |  |
| **SitePermissions** |  |
| **UserPermissions** |  |
| **DetailedEEEU** |  |
| **GroupPermissions** |  |
## ReportStatus Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **NotStarted** |  |
| **InProgress** |  |
| **InQueue** |  |
| **Completed** |  |
| **ToBeDeleted** |  |
| **NotFound** |  |
| **Failed** |  |
| **Archived** |  |
## ReportTypeEnum Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **Snapshot** |  |
| **RecentActivity** |  |
## RestrictedSearchMode Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **Disabled** |  |
| **Enabled** |  |
## RestrictedToRegion Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **NoRestriction** |  |
| **BlockMoveOnly** |  |
| **BlockFull** |  |
| **Unknown** |  |
## SandboxedCodeActivationCapabilities Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Check** |  |
| **Disabled** |  |
| **Enabled** |  |
## SecondaryAdministratorsFieldsData Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **secondaryAdministratorEmails** | string[] |  |
| **secondaryAdministratorLoginNames** | string[] |  |
| **siteId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SecondaryAdministratorsInfo Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **email** | string |  |
| **loginName** | string |  |
| **name** | string |  |
| **userPrincipalName** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SelectedSitesListOperations Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **Overwrite** |  |
| **Append** |  |
| **Remove** |  |
## SettingDataProperty Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AvailableInGraph** | bool |  |
| **AvailableInPowerShell** | bool |  |
| **AvailableInSharePointAdminCenter** | bool |  |
| **Category** | [SharePointTenantSettingCategory](#sharepointtenantsettingcategory-enum) |  |
| **Description** | string |  |
| **SettingName** | string |  |
| **SettingValue** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SharePointEmbeddedClientLogProperties Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Identifier** | string |  |
| **LogMessage** | string |  |
| **LogType** | [SharePointEmbeddedClientLogType](#sharepointembeddedclientlogtype-enum) |  |
| **Operation** | [SharePointEmbeddedClientOperation](#sharepointembeddedclientoperation-enum) |  |
| **OperationStatus** | [SharePointEmbeddedClientOperationStatus](#sharepointembeddedclientoperationstatus-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SharePointEmbeddedClientLogType Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **Medium** |  |
| **High** |  |
| **Unexpected** |  |
## SharePointEmbeddedClientOperation Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **ContainerTypeCreate** |  |
| **ContainerTypeBilling** |  |
| **AddSPOContainerTypeBilling** |  |
| **SetSPOContainerType** |  |
## SharePointEmbeddedClientOperationStatus Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **Success** |  |
| **ExpectedFailure** |  |
| **UnexpectedFailure** |  |
## SharePointTenantSettingCategory Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **All** |  |
| **AccessControl** |  |
| **ClassicSettings** |  |
| **Network** |  |
| **OneDrive** |  |
| **Organization** |  |
| **SharePoint** |  |
| **Sharing** |  |
## SharingType Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **anonymousLink** |  |
| **companyLink** |  |
| **secureLink** |  |
## SharingTypeLegacy Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **AnonymousLink** |  |
| **CompanyLink** |  |
| **SecureLink** |  |
## SiteAccessReportEntityEnum Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **All** |  |
| **SharingLinks_Anyone** |  |
| **SharingLinks_PeopleInYourOrg** |  |
| **SharingLinks_Guests** |  |
| **SensitivityLabelForFiles** |  |
| **EveryoneExceptExternalUsersAtSite** |  |
| **EveryoneExceptExternalUsersForItems** |  |
| **PermissionedUsers** |  |
| **PermissionsReport** |  |
## SiteAdministratorsFieldsData Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **siteAdministrators** | string[] |  |
| **siteId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SiteAdministratorsInfo Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **email** | string |  |
| **loginName** | string |  |
| **name** | string |  |
| **userPrincipalName** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SiteCreationProperties Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CompatibilityLevel** | int |  |
| **EnableAgreementsSolution** | bool |  |
| **Lcid** | uint |  |
| **Owner** | string |  |
| **StorageMaximumLevel** | long |  |
| **StorageWarningLevel** | long |  |
| **Template** | string |  |
| **TimeZoneId** | int |  |
| **Title** | string |  |
| **Url** | string |  |
| **UserCodeMaximumLevel** | double |  |
| **UserCodeWarningLevel** | double |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SiteInfoForSitePicker Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Error** | string |  |
| **SiteId** | Guid |  |
| **SiteName** | string |  |
| **Url** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SiteProperties Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AllowDownloadingNonWebViewableFiles** | bool |  |
| **AllowEditing** | bool |  |
| **AllowFileArchive** | bool |  |
| **AllowSelfServiceUpgrade** | bool |  |
| **AllowWebPropertyBagUpdateWhenDenyAddAndCustomizePagesIsEnabled** | bool |  |
| **AnonymousLinkExpirationInDays** | int |  |
| **AnyoneLinkRecommendedExpirationInDays** | int |  |
| **ApplyToExistingDocumentLibraries** | bool |  |
| **ApplyToNewDocumentLibraries** | bool |  |
| **ArchivedBy** | string |  |
| **ArchivedFileDiskUsed** | long |  |
| **ArchivedTime** | DateTime |  |
| **ArchiveStatus** | string |  |
| **AuthContextStrength** | string |  |
| **AuthenticationContextLimitedAccess** | bool |  |
| **AuthenticationContextName** | string |  |
| **AverageResourceUsage** | double |  |
| **BlockDownloadLinksFileType** | [BlockDownloadLinksFileTypes](#blockdownloadlinksfiletypes-enum) |  |
| **BlockDownloadMicrosoft365GroupIds** | Guid[] |  |
| **BlockDownloadPolicy** | bool |  |
| **BlockGuestsAsSiteAdmin** | SharingState |  |
| **BonusDiskQuota** | long |  |
| **ClearGroupId** | bool |  |
| **ClearRestrictedAccessControl** | bool |  |
| **CommentsOnSitePagesDisabled** | bool |  |
| **CompatibilityLevel** | int |  |
| **ConditionalAccessPolicy** | [SPOConditionalAccessPolicyType](#spoconditionalaccesspolicytype-enum) |  |
| **CreatedTime** | DateTime |  |
| **CurrentResourceUsage** | double |  |
| **DefaultLinkPermission** | [SharingPermissionType](#sharingpermissiontype-enum) |  |
| **DefaultLinkToExistingAccess** | bool |  |
| **DefaultLinkToExistingAccessReset** | bool |  |
| **DefaultMainLinkScope** | MainLinkAudience |  |
| **DefaultShareLinkRole** | Role |  |
| **DefaultShareLinkScope** | SharingScope |  |
| **DefaultSharingLinkType** | [SharingLinkType](#sharinglinktype-enum) |  |
| **DenyAddAndCustomizePages** | [DenyAddAndCustomizePagesStatus](#denyaddandcustomizepagesstatus-enum) |  |
| **Description** | string |  |
| **DisableAppViews** | [AppViewsPolicy](#appviewspolicy-enum) |  |
| **DisableClassicPageBaselineSecurityMode** | bool |  |
| **DisableCompanyWideSharingLinks** | [CompanyWideSharingLinksPolicy](#companywidesharinglinkspolicy-enum) |  |
| **DisableFlows** | [FlowsPolicy](#flowspolicy-enum) |  |
| **DisableSiteBranding** | bool |  |
| **EnableAutoExpirationVersionTrim** | bool |  |
| **ExcludeBlockDownloadPolicySiteOwners** | bool |  |
| **ExcludeBlockDownloadSharePointGroups** | string[] |  |
| **ExcludedBlockDownloadGroupIds** | Guid[] |  |
| **ExpireVersionsAfterDays** | int |  |
| **ExternalUserExpirationInDays** | int |  |
| **FileAnonymousLinkType** | AnonymousLinkType |  |
| **FileTypesForVersionExpiration** | string[] |  |
| **FolderAnonymousLinkType** | AnonymousLinkType |  |
| **GroupId** | Guid |  |
| **GroupOwnerLoginName** | string |  |
| **HasHolds** | bool |  |
| **HidePeoplePreviewingFiles** | bool |  |
| **HidePeopleWhoHaveListsOpen** | bool |  |
| **HubSiteId** | Guid |  |
| **IBMode** | string |  |
| **IBSegments** | Guid[] |  |
| **IBSegmentsToAdd** | Guid[] |  |
| **IBSegmentsToRemove** | Guid[] |  |
| **InheritVersionPolicyFromTenant** | bool |  |
| **IsAuthoritative** | bool |  |
| **IsGroupOwnerSiteAdmin** | bool |  |
| **IsHubSite** | bool |  |
| **IsTeamsChannelConnected** | bool |  |
| **IsTeamsConnected** | bool |  |
| **LastContentModifiedDate** | DateTime |  |
| **Lcid** | uint |  |
| **LimitedAccessFileType** | [SPOLimitedAccessFileType](#spolimitedaccessfiletype-enum) |  |
| **ListsShowHeaderAndNavigation** | bool |  |
| **LockIssue** | string |  |
| **LockReason** | int |  |
| **LockState** | string |  |
| **LoopDefaultSharingLinkRole** | Role |  |
| **LoopDefaultSharingLinkScope** | SharingScope |  |
| **MajorVersionLimit** | int |  |
| **MajorWithMinorVersionsLimit** | int |  |
| **MediaTranscription** | [MediaTranscriptionPolicyType](#mediatranscriptionpolicytype-enum) |  |
| **OrganizationLinkMaxExpirationInDays** | int |  |
| **OrganizationLinkRecommendedExpirationInDays** | int |  |
| **OverrideBlockUserInfoVisibility** | [SiteUserInfoVisibilityPolicyValue](#siteuserinfovisibilitypolicyvalue-enum) |  |
| **OverrideSharingCapability** | bool |  |
| **OverrideTenantAnonymousLinkExpirationPolicy** | bool |  |
| **OverrideTenantExternalUserExpirationPolicy** | bool |  |
| **OverrideTenantOrganizationLinkExpirationPolicy** | bool |  |
| **Owner** | string |  |
| **OwnerEmail** | string |  |
| **OwnerLoginName** | string |  |
| **OwnerName** | string |  |
| **PWAEnabled** | [PWAEnabledStatus](#pwaenabledstatus-enum) |  |
| **ReadOnlyAccessPolicy** | bool |  |
| **ReadOnlyForBlockDownloadPolicy** | bool |  |
| **ReadOnlyForUnmanagedDevices** | bool |  |
| **RelatedGroupId** | Guid |  |
| **RemoveVersionExpirationFileTypeOverride** | string[] |  |
| **RequestFilesLinkEnabled** | bool |  |
| **RequestFilesLinkExpirationInDays** | int |  |
| **RestrictAccessControlForAgenticUser** | bool |  |
| **RestrictContentOrgWideSearch** | bool |  |
| **RestrictedAccessControl** | bool |  |
| **RestrictedAccessControlGroups** | Guid[] |  |
| **RestrictedAccessControlGroupsToAdd** | Guid[] |  |
| **RestrictedAccessControlGroupsToRemove** | Guid[] |  |
| **RestrictedContentDiscoveryforCopilotAndAgents** | bool |  |
| **RestrictedToRegion** | [RestrictedToRegion](#restrictedtoregion-enum) |  |
| **SandboxedCodeActivationCapability** | [SandboxedCodeActivationCapabilities](#sandboxedcodeactivationcapabilities-enum) |  |
| **SensitivityLabel** | Guid |  |
| **SensitivityLabel2** | string |  |
| **SetOwnerWithoutUpdatingSecondaryAdmin** | bool |  |
| **SharingAllowedDomainList** | string |  |
| **SharingBlockedDomainList** | string |  |
| **SharingCapability** | [SharingCapabilities](#sharingcapabilities-enum) |  |
| **SharingDomainRestrictionMode** | [SharingDomainRestrictionModes](#sharingdomainrestrictionmodes-enum) |  |
| **SharingLockDownCanBeCleared** | bool |  |
| **SharingLockDownEnabled** | bool |  |
| **ShowPeoplePickerSuggestionsForGuestUsers** | bool |  |
| **SiteDefinedSharingCapability** | [SharingCapabilities](#sharingcapabilities-enum) |  |
| **SiteId** | Guid |  |
| **SocialBarOnSitePagesDisabled** | bool |  |
| **Status** | string |  |
| **StorageMaximumLevel** | long |  |
| **StorageQuotaType** | string |  |
| **StorageUsage** | long |  |
| **StorageWarningLevel** | long |  |
| **TeamsChannelType** | [TeamsChannelTypeValue](#teamschanneltypevalue-enum) |  |
| **Template** | string |  |
| **TimeZoneId** | int |  |
| **Title** | string |  |
| **TitleTranslations** | IEnumerable<SPResourceEntry> |  |
| **Url** | string |  |
| **UserCodeMaximumLevel** | double |  |
| **UserCodeWarningLevel** | double |  |
| **VersionCount** | long |  |
| **VersionPolicyFileTypeOverride** | [SPOFileVersionFileTypePolicySettings](#spofileversionfiletypepolicysettings-class)[] |  |
| **VersionSize** | long |  |
| **WebsCount** | int |  |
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
| **SiteProperties(ClientRuntimeContext context, string url)** |  |
| **SiteProperties(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **ClearSharingLockDown(ClientRuntimeContext context, string siteUrl)** | void |  |
| **Update()** | [SpoOperation](#spooperation-class) |  |
## SitePropertiesPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **AllowDownloadingNonWebViewableFiles** | string |  |
| **AllowEditing** | string |  |
| **AllowFileArchive** | string |  |
| **AllowSelfServiceUpgrade** | string |  |
| **AllowWebPropertyBagUpdateWhenDenyAddAndCustomizePagesIsEnabled** | string |  |
| **AnonymousLinkExpirationInDays** | string |  |
| **AnyoneLinkRecommendedExpirationInDays** | string |  |
| **ApplyToExistingDocumentLibraries** | string |  |
| **ApplyToNewDocumentLibraries** | string |  |
| **ArchivedBy** | string |  |
| **ArchivedFileDiskUsed** | string |  |
| **ArchivedTime** | string |  |
| **ArchiveStatus** | string |  |
| **AuthContextStrength** | string |  |
| **AuthenticationContextLimitedAccess** | string |  |
| **AuthenticationContextName** | string |  |
| **AverageResourceUsage** | string |  |
| **BlockDownloadLinksFileType** | string |  |
| **BlockDownloadMicrosoft365GroupIds** | string |  |
| **BlockDownloadPolicy** | string |  |
| **BlockGuestsAsSiteAdmin** | string |  |
| **BonusDiskQuota** | string |  |
| **ClearGroupId** | string |  |
| **ClearRestrictedAccessControl** | string |  |
| **CommentsOnSitePagesDisabled** | string |  |
| **CompatibilityLevel** | string |  |
| **ConditionalAccessPolicy** | string |  |
| **CreatedTime** | string |  |
| **CurrentResourceUsage** | string |  |
| **DefaultLinkPermission** | string |  |
| **DefaultLinkToExistingAccess** | string |  |
| **DefaultLinkToExistingAccessReset** | string |  |
| **DefaultMainLinkScope** | string |  |
| **DefaultShareLinkRole** | string |  |
| **DefaultShareLinkScope** | string |  |
| **DefaultSharingLinkType** | string |  |
| **DenyAddAndCustomizePages** | string |  |
| **Description** | string |  |
| **DisableAppViews** | string |  |
| **DisableClassicPageBaselineSecurityMode** | string |  |
| **DisableCompanyWideSharingLinks** | string |  |
| **DisableFlows** | string |  |
| **DisableSiteBranding** | string |  |
| **EnableAutoExpirationVersionTrim** | string |  |
| **ExcludeBlockDownloadPolicySiteOwners** | string |  |
| **ExcludeBlockDownloadSharePointGroups** | string |  |
| **ExcludedBlockDownloadGroupIds** | string |  |
| **ExpireVersionsAfterDays** | string |  |
| **ExternalUserExpirationInDays** | string |  |
| **FileAnonymousLinkType** | string |  |
| **FileTypesForVersionExpiration** | string |  |
| **FolderAnonymousLinkType** | string |  |
| **GroupId** | string |  |
| **GroupOwnerLoginName** | string |  |
| **HasHolds** | string |  |
| **HidePeoplePreviewingFiles** | string |  |
| **HidePeopleWhoHaveListsOpen** | string |  |
| **HubSiteId** | string |  |
| **IBMode** | string |  |
| **IBSegments** | string |  |
| **IBSegmentsToAdd** | string |  |
| **IBSegmentsToRemove** | string |  |
| **InheritVersionPolicyFromTenant** | string |  |
| **IsAuthoritative** | string |  |
| **IsGroupOwnerSiteAdmin** | string |  |
| **IsHubSite** | string |  |
| **IsTeamsChannelConnected** | string |  |
| **IsTeamsConnected** | string |  |
| **LastContentModifiedDate** | string |  |
| **Lcid** | string |  |
| **LimitedAccessFileType** | string |  |
| **ListsShowHeaderAndNavigation** | string |  |
| **LockIssue** | string |  |
| **LockReason** | string |  |
| **LockState** | string |  |
| **LoopDefaultSharingLinkRole** | string |  |
| **LoopDefaultSharingLinkScope** | string |  |
| **MajorVersionLimit** | string |  |
| **MajorWithMinorVersionsLimit** | string |  |
| **MediaTranscription** | string |  |
| **OrganizationLinkMaxExpirationInDays** | string |  |
| **OrganizationLinkRecommendedExpirationInDays** | string |  |
| **OverrideBlockUserInfoVisibility** | string |  |
| **OverrideSharingCapability** | string |  |
| **OverrideTenantAnonymousLinkExpirationPolicy** | string |  |
| **OverrideTenantExternalUserExpirationPolicy** | string |  |
| **OverrideTenantOrganizationLinkExpirationPolicy** | string |  |
| **Owner** | string |  |
| **OwnerEmail** | string |  |
| **OwnerLoginName** | string |  |
| **OwnerName** | string |  |
| **PWAEnabled** | string |  |
| **ReadOnlyAccessPolicy** | string |  |
| **ReadOnlyForBlockDownloadPolicy** | string |  |
| **ReadOnlyForUnmanagedDevices** | string |  |
| **RelatedGroupId** | string |  |
| **RemoveVersionExpirationFileTypeOverride** | string |  |
| **RequestFilesLinkEnabled** | string |  |
| **RequestFilesLinkExpirationInDays** | string |  |
| **RestrictAccessControlForAgenticUser** | string |  |
| **RestrictContentOrgWideSearch** | string |  |
| **RestrictedAccessControl** | string |  |
| **RestrictedAccessControlGroups** | string |  |
| **RestrictedAccessControlGroupsToAdd** | string |  |
| **RestrictedAccessControlGroupsToRemove** | string |  |
| **RestrictedContentDiscoveryforCopilotAndAgents** | string |  |
| **RestrictedToRegion** | string |  |
| **SandboxedCodeActivationCapability** | string |  |
| **SensitivityLabel** | string |  |
| **SensitivityLabel2** | string |  |
| **SetOwnerWithoutUpdatingSecondaryAdmin** | string |  |
| **SharingAllowedDomainList** | string |  |
| **SharingBlockedDomainList** | string |  |
| **SharingCapability** | string |  |
| **SharingDomainRestrictionMode** | string |  |
| **SharingLockDownCanBeCleared** | string |  |
| **SharingLockDownEnabled** | string |  |
| **ShowPeoplePickerSuggestionsForGuestUsers** | string |  |
| **SiteDefinedSharingCapability** | string |  |
| **SiteId** | string |  |
| **SocialBarOnSitePagesDisabled** | string |  |
| **Status** | string |  |
| **StorageMaximumLevel** | string |  |
| **StorageQuotaType** | string |  |
| **StorageUsage** | string |  |
| **StorageWarningLevel** | string |  |
| **TeamsChannelType** | string |  |
| **Template** | string |  |
| **TimeZoneId** | string |  |
| **Title** | string |  |
| **TitleTranslations** | string |  |
| **Url** | string |  |
| **UserCodeMaximumLevel** | string |  |
| **UserCodeWarningLevel** | string |  |
| **VersionCount** | string |  |
| **VersionPolicyFileTypeOverride** | string |  |
| **VersionSize** | string |  |
| **WebsCount** | string |  |
## SiteRenameStatesInTenantRename Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **NotStarted** |  |
| **InProgress** |  |
| **Success** |  |
| **AttentionRequired** |  |
## SiteReviewStatus Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **All** |  |
| **Pending** |  |
| **Failed** |  |
| **Completed** |  |
## SiteUserGroupInfo Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **userGroup** | IList<[UserInfo](#userinfo-class)> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SiteUserGroupsData Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **members** | [UserInfo](#userinfo-class)[] |  |
| **owners** | [UserInfo](#userinfo-class)[] |  |
| **siteId** | Guid |  |
| **visitors** | [UserInfo](#userinfo-class)[] |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SiteUserInfoVisibilityPolicyValue Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **OrganizationDefault** |  |
| **ApplyToNoUsers** |  |
| **ApplyToGuestAndExternalUsers** |  |
| **ApplyToInternalUsers** |  |
| **ApplyToAllUsers** |  |
## SPAuditDataCollectionResponse Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DataCollectionStatus** | [DataCollectionStatus](#datacollectionstatus-enum) |  |
| **OptInDateTime** | DateTime |  |
| **OptOutDateTime** | DateTime |  |
| **ReportEntity** | [OptInReportEntityType](#optinreportentitytype-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPContainerApplicationProperties Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ContainerTypeId** | Guid |  |
| **IsGovernableByAdmin** | bool |  |
| **OwningApplicationId** | Guid |  |
| **OwningApplicationName** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPContainerArchiveStatusFilterProperties Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **NotArchived** |  |
| **FullyArchived** |  |
| **RecentlyArchived** |  |
| **Reactivating** |  |
| **Archived** |  |
## SPContainerCollection Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ContainerCollection** | IList<[SPContainerProperties](#spcontainerproperties-class)> |  |
| **PagingToken** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPContainerCreationDateFilterBeforeDays Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **LastSeven** |  |
| **LastThirty** |  |
| **OlderThanSeven** |  |
| **OlderThanThirty** |  |
| **OlderThanNinety** |  |
## SPContainerFilterOrder Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ArchiveStatus** | [SPContainerArchiveStatusFilterProperties](#spcontainerarchivestatusfilterproperties-enum) |  |
| **CreatedBeforeDays** | [SPContainerCreationDateFilterBeforeDays](#spcontainercreationdatefilterbeforedays-enum) |  |
| **DeletedBeforeDays** | [SPContainerCreationDateFilterBeforeDays](#spcontainercreationdatefilterbeforedays-enum) |  |
| **FilteringApplicationId** | string |  |
| **FilteringApplicationName** | string |  |
| **FilteringContainerTypeId** | string |  |
| **FilteringField** | [SPContainerFilterProperties](#spcontainerfilterproperties-enum) |  |
| **FilteringSensitivityLabels** | IList<string> |  |
| **OpticalCharacterRecognitionEnabled** | bool |  |
| **OwnersCount** | [SPContainerOwnersFilterOwnerByCount](#spcontainerownersfilterownerbycount-enum) |  |
| **OwnershipType** | [SPContainerOwnershipTypeFilterProperties](#spcontainerownershiptypefilterproperties-enum) |  |
| **PrincipalOwnerIdentifier** | string |  |
| **PublisherName** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPContainerFilterProperties Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **CreationDateTime** |  |
| **ApplicationName** |  |
| **Publisher** |  |
| **OwnersCount** |  |
| **OpticalCharacterRecognitionEnabled** |  |
| **OwnershipType** |  |
| **PrincipalOwnerIdentifier** |  |
| **DeletionDateTime** |  |
| **ArchiveStatus** |  |
| **SensitivityLabel** |  |
## SPContainerOwnersFilterOwnerByCount Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **Zero** |  |
| **OneToFive** |  |
| **SixToFifteen** |  |
| **SixteenToThirty** |  |
| **ThirtyPlus** |  |
## SPContainerOwnershipTypeFilterProperties Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **TenantOwned** |  |
| **UserOwned** |  |
| **GroupOwned** |  |
| **ApplicationOwned** |  |
## SPContainerProperties Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AllowEditing** | bool |  |
| **ArchivedBy** | string |  |
| **ArchiveStatus** | ArchiveStatusType |  |
| **AuthenticationContextName** | string |  |
| **BlockDownloadPolicy** | bool |  |
| **ClearRestrictedAccessControl** | bool |  |
| **ConditionalAccessPolicy** | [SPOConditionalAccessPolicyType](#spoconditionalaccesspolicytype-enum) |  |
| **ContainerApiUrl** | string |  |
| **ContainerId** | string |  |
| **ContainerName** | string |  |
| **ContainerRedirectUrl** | string |  |
| **ContainerSiteUrl** | string |  |
| **ContainerTypeId** | Guid |  |
| **CreatedBy** | string |  |
| **CreatedOn** | DateTime |  |
| **Description** | string |  |
| **EnableRestrictedAccessControl** | bool |  |
| **ExcludeBlockDownloadPolicyContainerOwners** | bool |  |
| **IBMode** | string |  |
| **IBModeToSet** | string |  |
| **IBSegments** | Guid[] |  |
| **IBSegmentsToAdd** | Guid[] |  |
| **IBSegmentsToRemove** | Guid[] |  |
| **LastArchivedDateTime** | DateTime |  |
| **LimitedAccessFileType** | [SPOLimitedAccessFileType](#spolimitedaccessfiletype-enum) |  |
| **Managers** | IList<string> |  |
| **NewPrincipalOwnerIdentifier** | string |  |
| **Owners** | IList<string> |  |
| **OwnersCount** | int |  |
| **OwnershipType** | string |  |
| **OwningApplicationId** | Guid |  |
| **OwningApplicationName** | string |  |
| **PrincipalOwnerIdentifier** | string |  |
| **Readers** | IList<string> |  |
| **ReadOnlyForBlockDownloadPolicy** | bool |  |
| **ReadOnlyForUnmanagedDevices** | bool |  |
| **RestrictContentOrgWideSearch** | bool |  |
| **RestrictedAccessControlGroups** | Guid[] |  |
| **RestrictedAccessControlGroupsToAdd** | Guid[] |  |
| **RestrictedAccessControlGroupsToRemove** | Guid[] |  |
| **SensitivityLabel** | string |  |
| **SharingAllowedDomainList** | string |  |
| **SharingBlockedDomainList** | string |  |
| **SharingDomainRestrictionMode** | [SharingDomainRestrictionModes](#sharingdomainrestrictionmodes-enum) |  |
| **Status** | string |  |
| **StorageMaximumLevel** | long |  |
| **StorageUsed** | long |  |
| **TransferFromPrincipalOwnerIdentifier** | string |  |
| **Writers** | IList<string> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPContainerSearchParameters Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **SearchText** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPContainerSortOrder Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Ascending** | bool |  |
| **SortingField** | [SPContainerSortProperties](#spcontainersortproperties-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPContainerSortProperties Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **CreationDateTime** |  |
| **StorageUsed** |  |
| **DeletionDateTime** |  |
## SPContainerTypeBillingClassification Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **Standard** |  |
| **Trial** |  |
| **DirectToCustomer** |  |
## SPContainerTypeBillingProperties Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AzureSubscriptionId** | Guid |  |
| **BillingPolicyId** | Guid |  |
| **Region** | string |  |
| **ResourceGroup** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPContainerTypeConfigurationProperties Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AnonymousLinkExpirationInDays** | int |  |
| **ApplicationRedirectUrl** | string |  |
| **Classification** | [SPContainerTypeBillingClassification](#spcontainertypebillingclassification-enum) |  |
| **ContainerTypeId** | Guid |  |
| **ContainerTypeName** | string |  |
| **CopilotEmbeddedChatHosts** | IList<string> |  |
| **IsArchiveEnabled** | [NullableBoolean](#nullableboolean-enum) |  |
| **IsDiscoverablilityDisabled** | [NullableBoolean](#nullableboolean-enum) |  |
| **IsMoveDisabled** | [NullableBoolean](#nullableboolean-enum) |  |
| **IsRenameDisabled** | [NullableBoolean](#nullableboolean-enum) |  |
| **IsSharingRestricted** | [NullableBoolean](#nullableboolean-enum) |  |
| **OverrideTenantWhoCanShareAnonymousAllowList** | [NullableBoolean](#nullableboolean-enum) |  |
| **OverrideTenantWhoCanShareAuthenticatedGuestAllowList** | [NullableBoolean](#nullableboolean-enum) |  |
| **OwningAppId** | Guid |  |
| **ShouldUseLegacyItemWebUrl** | [NullableBoolean](#nullableboolean-enum) |  |
| **WhoCanShareAnonymousAllowList** | Guid[] |  |
| **WhoCanShareAuthenticatedGuestAllowList** | Guid[] |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPContainerTypeProperties Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ApplicationRedirectUrl** | string |  |
| **AzureSubscriptionId** | Guid |  |
| **BillingProperties** | [SPContainerTypeBillingProperties](#spcontainertypebillingproperties-class) |  |
| **ContainerTypeId** | Guid |  |
| **CreationDate** | string |  |
| **DisplayName** | string |  |
| **ExpiryDate** | string |  |
| **IsArchiveEnabled** | [NullableBoolean](#nullableboolean-enum) |  |
| **IsBillingProfileRequired** | bool |  |
| **IsGovernableByAdmin** | bool |  |
| **IsGovernableByAdminNullable** | [NullableBoolean](#nullableboolean-enum) |  |
| **OwningAppId** | Guid |  |
| **OwningTenantId** | Guid |  |
| **Region** | string |  |
| **ResourceGroup** | string |  |
| **SPContainerTypeBillingClassification** | [SPContainerTypeBillingClassification](#spcontainertypebillingclassification-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPContainerTypeStatus Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **BillingClassification** | [SPContainerTypeBillingClassification](#spcontainertypebillingclassification-enum) |  |
| **ContainerTypeId** | Guid |  |
| **IsActiveBillingProfile** | bool |  |
| **IsArchivable** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPContainerTypeTenantType Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **OwningTenant** |  |
| **ConsumingTenant** |  |
## SPDataGovernanceClientException Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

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
| **SPDataGovernanceClientException(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SPDataGovernanceInsightCreateParameters Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CountOfUsersMoreThan** | int |  |
| **FileSensitivityLabelGUID** | string |  |
| **FileSensitivityLabelName** | string |  |
| **Name** | string |  |
| **Privacy** | string |  |
| **ReportEntity** | [ReportEntityEnum](#reportentityenum-enum) |  |
| **ReportType** | [ReportTypeEnum](#reporttypeenum-enum) |  |
| **SiteSensitivityLabelGUID** | IList<Guid> |  |
| **Template** | IList<[TemplateEnum](#templateenum-enum)> |  |
| **UserEmailList** | IList<string> |  |
| **UserIDList** | IList<Guid> |  |
| **Workload** | [WorkloadEnum](#workloadenum-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPDataGovernanceInsightExportedReport Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CreatedDateTime** | string |  |
| **LabelName** | string |  |
| **ReportContent** | string |  |
| **ReportEntity** | string |  |
| **ReportNameEEEU** | string |  |
| **ReportNameSitePermissions** | string |  |
| **ReportNameUserPermissions** | string |  |
| **SharingLinkType** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPDataGovernanceInsightMetadata Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ReportId** | Guid |  |
| **Status** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPDataGovernanceInsightQueryParameters Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **IncludeWorkload** | bool |  |
| **ReportEntity** | [ReportEntityEnum](#reportentityenum-enum) |  |
| **Workload** | [WorkloadEnum](#workloadenum-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPDataGovernanceInsightResponse Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CountOfSitesInReport** | int |  |
| **CountOfSitesInReportUserPermissions** | int |  |
| **CountOfSitesInTenant** | int |  |
| **CountOfSitesInTenantUserPermissions** | int |  |
| **CreatedDateTime** | string |  |
| **DetailedEEEUCountOfSitesInReport** | int |  |
| **DetailedEEEURecipients** | string |  |
| **DetailedEEEUReportMaxRowCount** | int |  |
| **DetailedEEEUSchemaVersion** | int |  |
| **EEEUType** | string |  |
| **EntriesWithNoData** | IList<string> |  |
| **InvalidEntries** | IList<string> |  |
| **InvalidUserEntries** | IList<string> |  |
| **LabelId** | Guid |  |
| **LabelName** | string |  |
| **PrivacyEEEU** | IList<string> |  |
| **PrivacySitePermissions** | string |  |
| **ReportEndTimeEEEU** | string |  |
| **ReportEndTimeSharingLink** | string |  |
| **ReportEntity** | string |  |
| **ReportFormat** | string |  |
| **ReportId** | Guid |  |
| **ReportNameEEEU** | string |  |
| **ReportNameSitePermissions** | string |  |
| **ReportNameUserPermissions** | string |  |
| **ReportStartTimeEEEU** | string |  |
| **ReportStartTimeSharingLink** | string |  |
| **ReportType** | string |  |
| **SensitivityEEEU** | IList<string> |  |
| **SensitivitySitePermissions** | IList<string> |  |
| **SharingLinkType** | string |  |
| **SitesFoundEEEU** | int |  |
| **SitesFoundSharingLink** | int |  |
| **Status** | string |  |
| **TargetGroupNames** | IList<string> |  |
| **TemplatesEEEU** | IList<string> |  |
| **TemplatesSitePermissions** | IList<string> |  |
| **TriggeredDateTime** | string |  |
| **UserEmailList** | IList<string> |  |
| **UserID** | Guid |  |
| **UserIDList** | IList<Guid> |  |
| **UserLimit** | int |  |
| **Variation** | string |  |
| **Version** | string |  |
| **Workload** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPDataGovernanceInsightRestApiClient Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: [SPDataGovernanceRestApiClientBase](#spdatagovernancerestapiclientbase-class)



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
| **SPDataGovernanceInsightRestApiClient(ClientRuntimeContext context, ObjectPath objectPath)** |  |
| **SPDataGovernanceInsightRestApiClient(ClientRuntimeContext context, string authorizationHeader, string url, string userAgent)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **CreateDataAccessGovernanceReport([ReportEntityEnum](#reportentityenum-enum) reportEntity, [WorkloadEnum](#workloadenum-enum) workload, [ReportTypeEnum](#reporttypeenum-enum) reportType, string fileSensitivityLabelName, string fileSensitivityLabelGUID, string name, IList<[TemplateEnum](#templateenum-enum)> template, string privacy, IList<Guid> siteSensitivityLabelGUID, int countOfUsersMoreThan)** | ClientResult<[SPDataGovernanceInsightMetadata](#spdatagovernanceinsightmetadata-class)> |  |
| **CreateDataAccessGovernanceReportV2([ReportEntityEnum](#reportentityenum-enum) reportEntity, [WorkloadEnum](#workloadenum-enum) workload, [ReportTypeEnum](#reporttypeenum-enum) reportType, string fileSensitivityLabelName, string fileSensitivityLabelGUID, string name, IList<[TemplateEnum](#templateenum-enum)> template, string privacy, IList<Guid> siteSensitivityLabelGUID, int countOfUsersMoreThan, IList<Guid> userIDList)** | ClientResult<[SPDataGovernanceInsightMetadata](#spdatagovernanceinsightmetadata-class)> |  |
| **CreateDataAccessGovernanceReportV3([ReportEntityEnum](#reportentityenum-enum) reportEntity, [WorkloadEnum](#workloadenum-enum) workload, [ReportTypeEnum](#reporttypeenum-enum) reportType, string fileSensitivityLabelName, string fileSensitivityLabelGUID, string name, IList<[TemplateEnum](#templateenum-enum)> template, string privacy, IList<Guid> siteSensitivityLabelGUID, int countOfUsersMoreThan, IList<string> userEmailList)** | ClientResult<[SPDataGovernanceInsightMetadata](#spdatagovernanceinsightmetadata-class)> |  |
| **CreateDataAccessGovernanceReportV4([SPDataGovernanceInsightCreateParameters](#spdatagovernanceinsightcreateparameters-class) request)** | ClientResult<[SPDataGovernanceInsightMetadata](#spdatagovernanceinsightmetadata-class)> |  |
| **ExportSPODataAccessGovernanceInsight(Guid reportId)** | ClientResult<string> |  |
| **ExportSPODataAccessGovernanceInsightV2(Guid reportId)** | ClientResult<string> |  |
| **ExportSPODataAccessGovernanceInsightV3(Guid reportId)** | ClientResult<string> |  |
| **GetSPOAuditDataCollectionForAllReports()** | IList<[SPAuditDataCollectionResponse](#spauditdatacollectionresponse-class)> |  |
| **GetSPOAuditDataCollectionForReport([OptInReportEntityEnum](#optinreportentityenum-enum) reportEntity)** | IList<[SPAuditDataCollectionResponse](#spauditdatacollectionresponse-class)> |  |
| **GetSPODataAccessGovernanceInsight([ReportEntityEnum](#reportentityenum-enum) reportEntity, [WorkloadEnum](#workloadenum-enum) workLoad)** | IList<[SPDataGovernanceInsightResponse](#spdatagovernanceinsightresponse-class)> |  |
| **GetSPODataAccessGovernanceInsightById(Guid reportId)** | ClientResult<[SPDataGovernanceInsightResponse](#spdatagovernanceinsightresponse-class)> |  |
| **GetSPODataAccessGovernanceInsightV2([ReportEntityEnum](#reportentityenum-enum) reportEntity)** | IList<[SPDataGovernanceInsightResponse](#spdatagovernanceinsightresponse-class)> |  |
| **GetSPODataAccessGovernanceInsightV3([SPDataGovernanceInsightQueryParameters](#spdatagovernanceinsightqueryparameters-class) request)** | IList<[SPDataGovernanceInsightResponse](#spdatagovernanceinsightresponse-class)> |  |
| **RemoveDataAccessGovernanceReport(Guid reportId)** | void |  |
| **SetOptInStatusForReports([OptInReportEntityEnum](#optinreportentityenum-enum) reportEntity, bool optInStatus)** | ClientResult<[SPAuditDataCollectionResponse](#spauditdatacollectionresponse-class)> |  |
| **SetOptInStatusForReportsV2([SPDataGovernanceOptInParameters](#spdatagovernanceoptinparameters-class) request)** | ClientResult<[SPAuditDataCollectionResponse](#spauditdatacollectionresponse-class)> |  |
## SPDataGovernanceOptInParameters Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **OptInStatus** | bool |  |
| **ReportEntity** | [OptInReportEntityEnum](#optinreportentityenum-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPDataGovernanceRestApiClientBase Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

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
| **SPDataGovernanceRestApiClientBase(ClientRuntimeContext context, ObjectPath objectPath)** |  |
| **SPDataGovernanceRestApiClientBase(ClientRuntimeContext context, string authorizationHeader, string url, string userAgent)** |  |
## SPDataGovernanceSARRestApiClient Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: [SPDataGovernanceRestApiClientBase](#spdatagovernancerestapiclientbase-class)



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
| **SPDataGovernanceSARRestApiClient(ClientRuntimeContext context, ObjectPath objectPath)** |  |
| **SPDataGovernanceSARRestApiClient(ClientRuntimeContext context, string authorizationHeader, string url, string userAgent)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetSPOSiteReview([SiteAccessReportEntityEnum](#siteaccessreportentityenum-enum) reportEntity, [SiteReviewStatus](#sitereviewstatus-enum) siteReviewtatus, Guid siteReviewID, Guid siteID)** | IList<[SPDataGovernanceSiteReviewsResponse](#spdatagovernancesitereviewsresponse-class)> |  |
| **StartSPOSiteReview(Guid detailedSourceReportId, Guid siteId, string adminComment)** | ClientResult<[SPDataGovernanceSARStartSiteReviewResponse](#spdatagovernancesarstartsitereviewresponse-class)> |  |
## SPDataGovernanceSARStartSiteReviewResponse Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AdminComment** | string |  |
| **Error** | [ErrorFacet](#errorfacet-class) |  |
| **ReportEntity** | [SiteAccessReportEntityEnum](#siteaccessreportentityenum-enum) |  |
| **ReviewId** | Guid |  |
| **ReviewInitiatedDateTime** | DateTime |  |
| **SiteId** | Guid |  |
| **SiteName** | string |  |
| **Status** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPDataGovernanceSiteReviewsResponse Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AdminComment** | string |  |
| **ReportCreatedDateTime** | DateTime |  |
| **ReportEndDateTime** | DateTime |  |
| **ReportEntity** | [SiteAccessReportEntityEnum](#siteaccessreportentityenum-enum) |  |
| **ReviewCompletedDateTime** | DateTime |  |
| **ReviewerComment** | string |  |
| **ReviewerEmail** | string |  |
| **ReviewId** | Guid |  |
| **ReviewInitiatedDateTime** | DateTime |  |
| **SiteId** | Guid |  |
| **SiteName** | string |  |
| **Status** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPDeletedContainerProperties Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ContainerId** | string |  |
| **ContainerName** | string |  |
| **CreatedOn** | DateTime |  |
| **DeletedOn** | DateTime |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPDeletedContainerTypeProperties Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ContainerTypeId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOAppBillingProperties Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ApplicationId** | Guid |  |
| **AzureRegion** | string |  |
| **IsActivated** | bool |  |
| **ResourceGroup** | string |  |
| **SubscriptionId** | Guid |  |
| **SubscriptionState** | string |  |
| **UsageCharges** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOContainerQueryParams Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FilterByColumnsList** | IList<[SPContainerFilterOrder](#spcontainerfilterorder-class)> |  |
| **OrderByColumnsList** | IList<[SPContainerSortOrder](#spcontainersortorder-class)> |  |
| **PagingToken** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOContentSecurityPolicyConfiguration Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObjectCollection<[SPOContentSecurityPolicyEntry](#spocontentsecuritypolicyentry-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [SPOContentSecurityPolicyEntry](#spocontentsecuritypolicyentry-class) |  |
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
| **SPOContentSecurityPolicyConfiguration(ClientRuntimeContext context)** |  |
| **SPOContentSecurityPolicyConfiguration(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Add(string source)** | void |  |
| **Remove(string source)** | void |  |
| **UpdateScriptSources(IList<string> added, IList<string> removed)** | void |  |
## SPOContentSecurityPolicyEntry Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Manual** | bool |  |
| **Modified** | DateTime |  |
| **Source** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOCopilotAgentInsightsCopilotAgentsOnSitesDetails Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AgentCreatedDate** | string |  |
| **CopilotName** | string |  |
| **CreatedBy** | string |  |
| **ExternalSharing** | string |  |
| **RestrictSiteAccessEnabled** | string |  |
| **RestrictSiteDiscoveryEnabled** | string |  |
| **Sensitivity** | string |  |
| **SiteName** | string |  |
| **SiteOwner** | string |  |
| **Template** | string |  |
| **URL** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOCopilotAgentInsightsReportMetadata Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CreatedDateTimeInUtc** | string |  |
| **Id** | Guid |  |
| **ReportPeriodInDays** | int |  |
| **Status** | [ReportStatus](#reportstatus-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOCopilotAgentInsightsRestApiClient Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: [SPDataGovernanceRestApiClientBase](#spdatagovernancerestapiclientbase-class)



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
| **SPOCopilotAgentInsightsRestApiClient(ClientRuntimeContext context, ObjectPath objectPath)** |  |
| **SPOCopilotAgentInsightsRestApiClient(ClientRuntimeContext context, string authorizationHeader, string url, string userAgent)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **CreateCopilotAgentInsightsReport(int reportPeriod)** | ClientResult<[SPOCopilotAgentInsightsReportMetadata](#spocopilotagentinsightsreportmetadata-class)> |  |
| **GetAllCopilotAgentInsightsReportsMetadata()** | IList<[SPOCopilotAgentInsightsReportMetadata](#spocopilotagentinsightsreportmetadata-class)> |  |
| **GetCopilotAgentInsightsFullReportContent(Guid reportId, string reportSubType, bool isFullDetails)** | ClientResult<string> |  |
| **GetCopilotAgentsOnSitesTopDetails(Guid reportId, bool isFullDetails)** | IList<[SPOCopilotAgentInsightsCopilotAgentsOnSitesDetails](#spocopilotagentinsightscopilotagentsonsitesdetails-class)> |  |
| **GetSiteDistributionsTopDetails(Guid reportId, bool isFullDetails)** | IList<[SPOCopilotAgentInsightsSiteDistribution](#spocopilotagentinsightssitedistribution-class)> |  |
| **GetTopSitesDetails(Guid reportId, bool isFullDetails)** | IList<[SPOCopilotAgentInsightsTopSitesDetails](#spocopilotagentinsightstopsitesdetails-class)> |  |
## SPOCopilotAgentInsightsSiteDistribution Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CopilotAgents** | int |  |
| **Sites** | int |  |
| **Template** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOCopilotAgentInsightsTopSitesDetails Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CopilotAgents** | int |  |
| **ExternalSharing** | string |  |
| **RestrictSiteAccessEnabled** | string |  |
| **RestrictSiteDiscoveryEnabled** | string |  |
| **Sensitivity** | string |  |
| **SiteName** | string |  |
| **SiteOwner** | string |  |
| **Template** | string |  |
| **URL** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOCopilotAgentInsightType Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **CopilotAgentsOnSites** |  |
| **TopSites** |  |
| **SiteDistribution** |  |
## SPOCopilotPromoUsage Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **IsCopilotPromoEligible** | bool |  |
| **IsCopilotPromoStatusEnabled** | bool |  |
| **MonthlyUsage** | IList<[MonthlyUsage](#monthlyusage-class)> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPODeletedSitePropertiesEnumerable Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObjectCollection<[DeletedSiteProperties](#deletedsiteproperties-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **NextStartIndex** | int |  |
| **NextStartIndexFromSharePoint** | string |  |
| **Item** | [DeletedSiteProperties](#deletedsiteproperties-class) |  |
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
| **SPODeletedSitePropertiesEnumerable(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SPODeletedSitePropertiesEnumerablePropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **NextStartIndex** | string |  |
| **NextStartIndexFromSharePoint** | string |  |
## SPOFileArchivePolicyInfo Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CreatedBy** | string |  |
| **CreatedOn** | DateTime |  |
| **FileTypeCriteria** | string[] |  |
| **FileTypeExclusionCriteria** | string[] |  |
| **LastAccessDateCriteria** | int |  |
| **LastModifiedBy** | string |  |
| **LastRunDate** | DateTime |  |
| **ModifiedDateTime** | DateTime |  |
| **Name** | string |  |
| **PolicyId** | Guid |  |
| **PolicyType** | string |  |
| **SiteCount** | int |  |
| **State** | string |  |
| **WhatIfMode** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOFileArchivePolicyReportInfo Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CompleteDate** | DateTime |  |
| **FilesArchivedCount** | long |  |
| **FilesEligibleForArchiveCount** | long |  |
| **GBsArchived** | double |  |
| **GBsEligibleForArchive** | double |  |
| **SiteProcessedCount** | int |  |
| **WhatIfMode** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOFileArchivePolicySiteInfo Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **PolicyId** | Guid |  |
| **SiteId** | Guid |  |
| **SiteUrl** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOFileArchivePolicyState Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **Active** |  |
| **Inactive** |  |
## SPOFileArchivePolicyType Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **AllSites** |  |
| **SelectedSites** |  |
| **AllODBSites** |  |
## SPOFileVersionBatchDeleteJobProgress Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **BatchDeleteMode** | FileVersionBatchDeleteMode |  |
| **CompleteTimeInUTC** | DateTime |  |
| **DeleteOlderThan** | DateTime |  |
| **ErrorMessage** | string |  |
| **FilesProcessed** | int |  |
| **FileTypeSelections** | string |  |
| **LastProcessTimeInUTC** | DateTime |  |
| **ListsProcessed** | int |  |
| **ListsSynced** | int |  |
| **ListSyncFailed** | int |  |
| **MajorVersionLimit** | int |  |
| **MajorWithMinorVersionsLimit** | int |  |
| **RequestTimeInUTC** | DateTime |  |
| **Status** | string |  |
| **StorageReleasedInBytes** | long |  |
| **SyncListPolicy** | bool |  |
| **Url** | string |  |
| **VersionsDeleted** | int |  |
| **VersionsFailed** | int |  |
| **VersionsProcessed** | int |  |
| **WorkItemId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOFileVersionExpirationReportJobProgress Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ErrorMessage** | string |  |
| **ReportUrl** | string |  |
| **Status** | string |  |
| **Url** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOFileVersionFileTypePolicySettings Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **EnableAutoExpirationVersionTrim** | bool |  |
| **ExpireVersionsAfter** | TimeSpan |  |
| **Extensions** | string[] |  |
| **MajorVersionLimit** | int |  |
| **MajorWithMinorVersionsLimit** | int |  |
| **Name** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOFileVersionPolicySettings Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **EnableAutoExpirationVersionTrim** | bool |  |
| **ExpireVersionsAfterDays** | int |  |
| **FileTypesForVersionExpiration** | string[] |  |
| **MajorVersionLimit** | int |  |
| **MajorWithMinorVersionsLimit** | int |  |
| **MinorVersionsEnabled** | bool |  |
| **VersioningEnabled** | bool |  |
| **VersionPolicyFileTypeOverride** | [SPOFileVersionFileTypePolicySettings](#spofileversionfiletypepolicysettings-class)[] |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOHubSiteUserRights Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Join** |  |
## SPOInsightsReportMetadata Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CreatedDateTimeInUtc** | string |  |
| **Id** | Guid |  |
| **Status** | [ReportStatus](#reportstatus-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOListParameters Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Id** | Guid |  |
| **Title** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOM365AgentInsightsM365AgentsOnSitesDetails Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AgentID** | string |  |
| **AgentName** | string |  |
| **AgentPlatform** | string |  |
| **AgentType** | string |  |
| **AgentVersion** | string |  |
| **Department** | string |  |
| **ExternalSharing** | string |  |
| **IncludeE7Fields** | bool |  |
| **Operations** | string |  |
| **RequestVolume** | long |  |
| **RestrictSiteAccessEnabled** | string |  |
| **RestrictSiteDiscoveryEnabled** | string |  |
| **Sensitivity** | string |  |
| **SiteID** | string |  |
| **SiteName** | string |  |
| **SiteOwner** | string |  |
| **SiteType** | string |  |
| **SiteURL** | string |  |
| **TotalAgents** | int |  |
| **TotalRequestVolume** | long |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOM365AgentInsightsReportMetadata Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CreatedDateTimeInUtc** | string |  |
| **Id** | Guid |  |
| **ReportPeriodInDays** | int |  |
| **Status** | [ReportStatus](#reportstatus-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOM365AgentInsightsRestApiClient Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: [SPDataGovernanceRestApiClientBase](#spdatagovernancerestapiclientbase-class)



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
| **SPOM365AgentInsightsRestApiClient(ClientRuntimeContext context, ObjectPath objectPath)** |  |
| **SPOM365AgentInsightsRestApiClient(ClientRuntimeContext context, string authorizationHeader, string url, string userAgent)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **CreateM365AgentInsightsReport(int reportPeriod)** | ClientResult<[SPOM365AgentInsightsReportMetadata](#spom365agentinsightsreportmetadata-class)> |  |
| **GetAllM365AgentInsightsReportsMetadata()** | IList<[SPOM365AgentInsightsReportMetadata](#spom365agentinsightsreportmetadata-class)> |  |
| **GetM365AgentInsightsFullReportContent(Guid reportId, string reportSubType, bool isFullDetails)** | ClientResult<string> |  |
| **GetM365AgentsOnSitesTopDetails(Guid reportId, bool isFullDetails)** | IList<[SPOM365AgentInsightsM365AgentsOnSitesDetails](#spom365agentinsightsm365agentsonsitesdetails-class)> |  |
| **GetSiteDistributionsTopDetails(Guid reportId, bool isFullDetails)** | IList<[SPOM365AgentInsightsSiteDistributionDetails](#spom365agentinsightssitedistributiondetails-class)> |  |
| **GetTop20AgentsTopDetails(Guid reportId, bool isFullDetails)** | IList<[SPOM365AgentInsightsTop20AgentsDetails](#spom365agentinsightstop20agentsdetails-class)> |  |
## SPOM365AgentInsightsSiteDistributionDetails Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Agents** | int |  |
| **RequestVolume** | long |  |
| **Sites** | int |  |
| **Template** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOM365AgentInsightsTop20AgentsDetails Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AgentName** | string |  |
| **AgentPlatform** | string |  |
| **AgentType** | string |  |
| **IncludeAgentPlatform** | bool |  |
| **IncludeOperations** | bool |  |
| **Operations** | string |  |
| **RequestVolume** | long |  |
| **SitesAccessed** | long |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOM365AgentInsightType Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **M365AgentsOnSites** |  |
| **SiteDistribution** |  |
| **Top20Agents** |  |
## SPOMalwareFile Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **File** | File |  |
| **FilePath** | ResourcePath |  |
| **MalwareInfo** | string |  |
| **MalwareStatus** | SPVirusCheckStatus |  |
| **SiteURL** | string |  |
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
| **SPOMalwareFile(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetMalwareFileStream()** | ClientResult<Stream> |  |
## SPOMalwareFileObjectPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **File** | string |  |
## SPOMalwareFilePropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **FilePath** | string |  |
| **MalwareInfo** | string |  |
| **MalwareStatus** | string |  |
| **SiteURL** | string |  |
## SpoOperation Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **HasTimedout** | bool |  |
| **IsComplete** | bool |  |
| **PollingInterval** | int |  |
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
| **SpoOperation(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SpoOperationPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **HasTimedout** | string |  |
| **IsComplete** | string |  |
| **PollingInterval** | string |  |
## SPOPortalLaunchValidationResult Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Message** | string |  |
| **ResultType** | [SPOPortalLaunchValidationResultTypes](#spoportallaunchvalidationresulttypes-enum) |  |
| **Warnings** | string[] |  |
| **WaveSetupContent** | string |  |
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
| **SPOPortalLaunchValidationResult(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SPOPortalLaunchValidationResultPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **Message** | string |  |
| **ResultType** | string |  |
| **Warnings** | string |  |
| **WaveSetupContent** | string |  |
## SPOPortalLaunchValidationResultTypes Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **Passed** |  |
| **ConfirmDefaultPage** |  |
| **ConfirmChange** |  |
| **Warning** |  |
| **Failed** |  |
## SPOPortalLaunchValidator Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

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
| **SPOPortalLaunchValidator(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SPORestrictedContentDiscoverabilityClient Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: [SPDataGovernanceRestApiClientBase](#spdatagovernancerestapiclientbase-class)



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
| **SPORestrictedContentDiscoverabilityClient(ClientRuntimeContext context, ObjectPath objectPath)** |  |
| **SPORestrictedContentDiscoverabilityClient(ClientRuntimeContext context, string authorizationHeader, string url, string userAgent)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **CreateRestrictedContentDiscoverabilityReport()** | ClientResult<[SPOInsightsReportMetadata](#spoinsightsreportmetadata-class)> |  |
| **GetAllRestrictedContentDiscoverabilityReports()** | IList<[SPOInsightsReportMetadata](#spoinsightsreportmetadata-class)> |  |
| **GetRestrictContentOrgWideSearchUsageInsightsReportContent(Guid reportId)** | IList<[SPORestrictedContentDiscoverabilitySiteDetails](#sporestrictedcontentdiscoverabilitysitedetails-class)> |  |
| **GetSPODataAccessGovernanceInsightById(Guid reportId)** | ClientResult<[SPOInsightsReportMetadata](#spoinsightsreportmetadata-class)> |  |
## SPORestrictedContentDiscoverabilitySiteDetails Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **LastModified** | DateTime |  |
| **SiteOwnerEmail** | string |  |
| **SiteTitle** | string |  |
| **SiteUrl** | string |  |
| **TimeCreated** | DateTime |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPORestrictedSiteCreationConfiguration Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AuditOnly** | bool |  |
| **Enabled** | bool |  |
| **GroupConfigurations** | IDictionary<string, string> |  |
| **Mode** | RestrictedSiteCreationMode |  |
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
| **SPORestrictedSiteCreationConfiguration(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SPORestrictedSiteCreationConfigurationForApps Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AppConfigurations** | IDictionary<string, string> |  |
| **AuditOnly** | bool |  |
| **Enabled** | bool |  |
| **Mode** | RestrictedSiteCreationMode |  |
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
| **SPORestrictedSiteCreationConfigurationForApps(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SPORestrictedSiteCreationConfigurationForAppsPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **AppConfigurations** | string |  |
| **AuditOnly** | string |  |
| **Enabled** | string |  |
| **Mode** | string |  |
## SPORestrictedSiteCreationConfigurationPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **AuditOnly** | string |  |
| **Enabled** | string |  |
| **GroupConfigurations** | string |  |
| **Mode** | string |  |
## SPOServicePrioritizationAppRegistration Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AppId** | string |  |
| **Enabled** | bool |  |
| **PolicyId** | string |  |
| **QuotaMultiplier** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOServicePrioritizationAppRegistrations Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Registrations** | IList<[SPOServicePrioritizationAppRegistration](#sposerviceprioritizationappregistration-class)> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOServicePrioritizationBillingPayload Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AzureRegion** | string |  |
| **AzureSubscription** | string |  |
| **Feature** | string |  |
| **FriendlyName** | string |  |
| **IdentityId** | string |  |
| **IdentityType** | string |  |
| **PolicyId** | string |  |
| **ResourceGroup** | string |  |
| **Scope** | string |  |
| **Service** | string |  |
| **Tags** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOServicePrioritizationPolicyFromTenantStore Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AzureRegion** | string |  |
| **AzureSubscriptionId** | Guid |  |
| **FriendlyName** | string |  |
| **PolicyId** | Guid |  |
| **ResourceGroup** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SpoSiteLockState Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **Unlock** |  |
| **NoAdditions** |  |
| **ReadOnly** |  |
| **NoAccess** |  |
## SPOSitePropertiesEnumerable Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObjectCollection<[SiteProperties](#siteproperties-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **NextStartIndex** | int |  |
| **NextStartIndexFromSharePoint** | string |  |
| **Item** | [SiteProperties](#siteproperties-class) |  |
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
| **SPOSitePropertiesEnumerable(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SPOSitePropertiesEnumerableFilter Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ArchivedBy** | string |  |
| **ArchivedTime** | DateTime |  |
| **ArchiveStatus** | string |  |
| **Filter** | string |  |
| **GroupIdDefined** | int |  |
| **IncludeDetail** | bool |  |
| **IncludePersonalSite** | [PersonalSiteFilter](#personalsitefilter-enum) |  |
| **IncludeSystemUserSite** | bool |  |
| **IsAuthoritative** | bool |  |
| **StartIndex** | string |  |
| **Template** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOSitePropertiesEnumerablePropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **NextStartIndex** | string |  |
| **NextStartIndexFromSharePoint** | string |  |
## SPOTenantCdnPolicy Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **PolicyType** | [SPOTenantCdnPolicyType](#spotenantcdnpolicytype-enum) |  |
| **PolicyValue** | string |  |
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
| **SPOTenantCdnPolicy(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SPOTenantCdnPolicyPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **PolicyType** | string |  |
| **PolicyValue** | string |  |
## SPOTenantCdnPolicyType Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **IncludeFileExtensions** |  |
| **ExcludeRestrictedSiteClassifications** |  |
| **ExcludeIfNoScriptDisabled** |  |
| **ExcludeRestrictedSiteClassificationsFileExtensions** |  |
## SPOTenantCdnType Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **Public** |  |
| **Private** |  |
| **None** |  |
## SPOTenantGroupIdentityMapping Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **GroupType** | TenantIdentityMappingGroupType |  |
| **SourceGroupObjectId** | Guid |  |
| **SourceTenantCompanyId** | Guid |  |
| **TargetGroupName** | string |  |
| **TargetGroupObjectId** | Guid |  |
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
| **SPOTenantGroupIdentityMapping(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SPOTenantGroupIdentityMappingPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **GroupType** | string |  |
| **SourceGroupObjectId** | string |  |
| **SourceTenantCompanyId** | string |  |
| **TargetGroupName** | string |  |
| **TargetGroupObjectId** | string |  |
## SPOTenantInstance Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DataLocation** | string |  |
| **IsDefaultDataLocation** | bool |  |
| **MySiteHostUrl** | string |  |
| **PortalUrl** | string |  |
| **RootSiteUrl** | string |  |
| **TenantAdminUrl** | string |  |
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
| **SPOTenantInstance(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SPOTenantInstancePropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **DataLocation** | string |  |
| **IsDefaultDataLocation** | string |  |
| **MySiteHostUrl** | string |  |
| **PortalUrl** | string |  |
| **RootSiteUrl** | string |  |
| **TenantAdminUrl** | string |  |
## SPOTenantOdbFeature Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **FeatureDescription** | string |  |
| **FeatureId** | Guid |  |
| **FeatureName** | string |  |
| **Message** | string |  |
| **Scope** | FeatureScope |  |
| **UserPrincipleName** | string |  |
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
| **SPOTenantOdbFeature(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SPOTenantOdbFeaturePropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **FeatureDescription** | string |  |
| **FeatureId** | string |  |
| **FeatureName** | string |  |
| **Message** | string |  |
| **Scope** | string |  |
| **UserPrincipleName** | string |  |
## SPOTenantSiteUserInvitation Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DocId** | Guid |  |
| **EmailAddress** | string |  |
| **ShareId** | Guid |  |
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
| **SPOTenantSiteUserInvitation(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SPOTenantSiteUserInvitationPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **DocId** | string |  |
| **EmailAddress** | string |  |
| **ShareId** | string |  |
| **SiteId** | string |  |
| **WebId** | string |  |
## SPOTenantUserIdentityMapping Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **SourceTenantCompanyId** | Guid |  |
| **SourceUserKey** | string |  |
| **TargetUserEmail** | string |  |
| **TargetUserPuid** | string |  |
| **TargetUserUpn** | string |  |
| **UserType** | TenantIdentityMappingUserType |  |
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
| **SPOTenantUserIdentityMapping(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SPOTenantUserIdentityMappingPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **SourceTenantCompanyId** | string |  |
| **SourceUserKey** | string |  |
| **TargetUserEmail** | string |  |
| **TargetUserPuid** | string |  |
| **TargetUserUpn** | string |  |
| **UserType** | string |  |
## SPOTenantVersionPolicyImpact Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **TrimCount** | int |  |
| **TrimStorageGB** | double |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOTenantWebTemplate Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CompatibilityLevel** | int |  |
| **Description** | string |  |
| **DisplayCategory** | string |  |
| **Id** | int |  |
| **Lcid** | uint |  |
| **Name** | string |  |
| **Title** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPOTenantWebTemplateCollection Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObjectCollection<[SPOTenantWebTemplate](#spotenantwebtemplate-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [SPOTenantWebTemplate](#spotenantwebtemplate-class) |  |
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
| **SPOTenantWebTemplateCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SPOWebAppServicePrincipalPublic Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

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
| **SPOWebAppServicePrincipalPublic(ClientRuntimeContext context)** |  |
| **SPOWebAppServicePrincipalPublic(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **AddCustomSpfx3rdPartyAppPrincipal(string appId, string appUri, string clientSecret)** | void |  |
| **GetCustomSpfx3rdPartyAppPrincipal()** | Spfx3rdPartyCustomPrincipalInfo |  |
| **RemoveCustomSpfx3rdPartyAppPrincipal()** | void |  |
| **UpdateCustomSpfx3rdPartyAppPrincipalClientSecret(string clientSecret)** | void |  |
## SPSitePage Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CreatedBy** | string |  |
| **CreatedDateTime** | DateTime |  |
| **LastModifiedDateTime** | DateTime |  |
| **Name** | string |  |
| **Title** | string |  |
| **UniqueId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPSitePageCopyJobProgress Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ErrorMessage** | string |  |
| **JobState** | string |  |
| **NewPageUrl** | string |  |
| **SourcePageName** | string |  |
| **StatusMessage** | string |  |
| **WorkItemId** | Guid |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPSyntexApplicationProperties Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ApplicationId** | Guid |  |
| **ApplicationName** | string |  |
| **Applications** | IList<Guid> |  |
| **AppOnlyPermissions** | IList<string> |  |
| **CopilotEmbeddedChatHosts** | IList<string> |  |
| **DelegatedPermissions** | IList<string> |  |
| **EnableAutoExpirationVersionTrim** | [NullableBoolean](#nullableboolean-enum) |  |
| **ExpireVersionsAfterDays** | int |  |
| **FileTypesForVersionExpiration** | string[] |  |
| **ItemMajorVersionLimit** | int |  |
| **OverrideTenantSharingCapability** | bool |  |
| **OverrideTenantSharingCapabilityNullable** | [NullableBoolean](#nullableboolean-enum) |  |
| **OwningApplicationId** | Guid |  |
| **OwningApplicationName** | string |  |
| **RemoveVersionExpirationFileTypeOverride** | string[] |  |
| **SharingCapability** | [SharingCapabilities](#sharingcapabilities-enum) |  |
| **VersionPolicyFileTypeOverride** | [SPOFileVersionFileTypePolicySettings](#spofileversionfiletypepolicysettings-class)[] |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SPSyntexManagementUtilities Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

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
| **SPSyntexManagementUtilities(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **CheckIfKnowledgeAgentManagementIsAllowed(ClientRuntimeContext context, Site adminSite)** | void |  |
| **CheckIfSyntexManagementIsAllowed(ClientRuntimeContext context, Site adminSite)** | ClientResult<[SyntexCheckManagementAllowedResponse](#syntexcheckmanagementallowedresponse-class)> |  |
| **ConvertKnowledgeAgentScopeToTenantSettings(ClientRuntimeContext context, [KnowledgeAgentFeatureScopeValue](#knowledgeagentfeaturescopevalue-enum) input, string parameterName)** | ClientResult<[SyntexFeatureScopeSettingsValues](#syntexfeaturescopesettingsvalues-class)> |  |
| **ConvertScopeToTenantSettings(ClientRuntimeContext context, [SyntexFeatureScopeValue](#syntexfeaturescopevalue-enum) input, string parameterName)** | ClientResult<[SyntexFeatureScopeSettingsValues](#syntexfeaturescopesettingsvalues-class)> |  |
| **GetContentCenterSiteInfoFromURL(ClientRuntimeContext context, string siteUrl)** | ClientResult<[SiteInfoForSitePicker](#siteinfoforsitepicker-class)> |  |
| **GetModifiedSelectedSitesList(ClientRuntimeContext context, Site adminSite, IEnumerable<Guid> currentSiteIds, string[] inputSiteUrls, [SelectedSitesListOperations](#selectedsiteslistoperations-enum) operation, string parameterName)** | ClientResult<[SyntexGetModifiedListResponse](#syntexgetmodifiedlistresponse-class)> |  |
| **IsKnowledgeAgentManagementAllowed(ClientRuntimeContext context, Site adminSite)** | ClientResult<bool> |  |
## SPSyntexOCRBackfillTrigger Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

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
| **SPSyntexOCRBackfillTrigger(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **TriggerOCRBackfillBySiteUrl(ClientRuntimeContext context, string targetSiteUrl)** | ClientResult<bool> |  |
## SyntexBillingContext Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ActivationStatus** | [SyntexConsumptionBillingActivationStatus](#syntexconsumptionbillingactivationstatus-enum) |  |
| **AzureResourceId** | string |  |
| **AzureSubscriptionState** | [AzureSubscriptionState](#azuresubscriptionstate-enum) |  |
| **EnabledFeatures** | [SyntexConsumptionBillingEnabledFeatures](#syntexconsumptionbillingenabledfeatures-enum) |  |
| **Location** | string |  |
| **Updated** | DateTime |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SyntexCheckManagementAllowedResponse Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **allowedBillingOnly** | bool |  |
| **allowedLicenseOrBilling** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SyntexConsumptionBillingActivationStatus Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **None** |  |
| **Active** |  |
## SyntexConsumptionBillingEnabledFeatures Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **DocumentUnderstanding** |  |
| **ContentAssembly** |  |
## SyntexFeatureScopeSettingsValues Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Enabled** | bool |  |
| **FileName** | string |  |
| **SiteScopingMode** | int |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SyntexFeatureScopeValue Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **NoSites** |  |
| **AllSites** |  |
| **SelectedSites** |  |
## SyntexGetModifiedListResponse Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **IgnoredUrlsList** | IEnumerable<string> |  |
| **ModifiedSelectedSitesList** | IEnumerable<Guid> |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SyntexPowerAppsEnvironmentsContext Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Environments** | IEnumerable<[PowerAppsEnvironmentContext](#powerappsenvironmentcontext-class)> |  |
| **TimerJobSyncDisabled** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SyntexPremiumFeatureSettings Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **SiteList** | IEnumerable<Guid> |  |
| **SiteListFileName** | string |  |
| **Status** | [SyntexSiteSpecificFeatureStatus](#syntexsitespecificfeaturestatus-enum) |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## SyntexSiteSpecificFeatureStatus Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **Disabled** |  |
| **Enabled** |  |
| **EnabledWithNoSites** |  |
| **DisabledWithNoSites** |  |
## TeamsChannelTypeValue Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **PrivateChannel** |  |
| **SharedChannel** |  |
| **StandardChannel** |  |
## TemplateEnum Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **AllSites** |  |
| **ClassicSites** |  |
| **CommunicationSites** |  |
| **TeamSites** |  |
| **OtherSites** |  |
## Tenant Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AddressbarLinkPermission** | Role |  |
| **AIBuilderDefaultPowerAppsEnvironment** | string |  |
| **AIBuilderEnabled** | bool |  |
| **AIBuilderEnabledInContentCenter** | int |  |
| **AIBuilderSiteInfoList** | IEnumerable<[SiteInfoForSitePicker](#siteinfoforsitepicker-class)> |  |
| **AIBuilderSiteList** | IEnumerable<Guid> |  |
| **AIBuilderSiteListFileName** | string |  |
| **AllOrganizationSecurityGroupId** | Guid |  |
| **AllowAnonymousMeetingParticipantsToAccessWhiteboards** | SharingState |  |
| **AllowAppsBypassOfUnmanagedDevicePolicy** | bool |  |
| **AllowClassicPublishingSiteCreation** | bool |  |
| **AllowCommentsTextOnEmailEnabled** | bool |  |
| **AllowDownloadingNonWebViewableFiles** | bool |  |
| **AllowedDomainListForSyncClient** | IList<Guid> |  |
| **AllowEditing** | bool |  |
| **AllowEveryoneExceptExternalUsersClaimInPrivateSite** | bool |  |
| **AllowFileArchive** | bool |  |
| **AllowFileArchiveOnNewSitesByDefault** | bool |  |
| **AllowGuestUserShareToUsersNotInSiteCollection** | bool |  |
| **AllowLegacyAuthProtocolsEnabledSetting** | bool |  |
| **AllowLegacyBrowserAuthProtocolsEnabledSetting** | bool |  |
| **AllowLimitedAccessOnUnmanagedDevices** | bool |  |
| **AllowOverrideForBlockUserInfoVisibility** | bool |  |
| **AllowSelectSecurityGroupsInSPSitesList** | IList<string> |  |
| **AllowSelectSGsInODBListInTenant** | IList<string> |  |
| **AllowSensitivityLabelOnRecords** | bool |  |
| **AllowSharingOutsideRestrictedAccessControlGroups** | bool |  |
| **AllowWebPropertyBagUpdateWhenDenyAddAndCustomizePagesIsEnabled** | bool |  |
| **AmplifyAdminSettings** | string |  |
| **AnyoneLinkTrackUsers** | bool |  |
| **AppAccessInformationBarriersAllowList** | Guid[] |  |
| **AppBypassInformationBarriers** | bool |  |
| **ApplyAppEnforcedRestrictionsToAdHocRecipients** | bool |  |
| **AppOnlyBypassPeoplePickerPolicies** | bool |  |
| **ArchivedFileStorageUsageMB** | long |  |
| **ArchiveRedirectUrl** | string |  |
| **AuthContextResilienceMode** | SPResilienceModeType |  |
| **AutofillColumnsCustomModelEnabled** | bool |  |
| **AutofillColumnsCustomModelSettings** | IEnumerable<SyntexCustomModelSetting> |  |
| **AutofillColumnsEnabled** | bool |  |
| **AutofillColumnsSiteInfoList** | IEnumerable<[SiteInfoForSitePicker](#siteinfoforsitepicker-class)> |  |
| **AutofillColumnsSiteList** | IEnumerable<Guid> |  |
| **AutofillColumnsSiteListFileName** | string |  |
| **BaselineSecurityModeThirdPartyAppHPA** | BaselineSecurityModeThirdPartyAppHPASetting |  |
| **BccExternalSharingInvitations** | bool |  |
| **BccExternalSharingInvitationsList** | string |  |
| **BlockAccessOnUnmanagedDevices** | bool |  |
| **BlockAppAccessWithAuthenticationContext** | bool |  |
| **BlockDownloadFileTypeIds** | SPBlockDownloadFileTypeId[] |  |
| **BlockDownloadFileTypePolicy** | bool |  |
| **BlockDownloadLinksFileType** | [BlockDownloadLinksFileTypes](#blockdownloadlinksfiletypes-enum) |  |
| **BlockDownloadOfAllFilesForGuests** | bool |  |
| **BlockDownloadOfAllFilesOnUnmanagedDevices** | bool |  |
| **BlockDownloadOfViewableFilesForGuests** | bool |  |
| **BlockDownloadOfViewableFilesOnUnmanagedDevices** | bool |  |
| **BlockMacSync** | bool |  |
| **BlockSendLabelMismatchEmail** | bool |  |
| **BlockUserInfoVisibility** | string |  |
| **BlockUserInfoVisibilityInOneDrive** | [TenantBrowseUserInfoPolicyValue](#tenantbrowseuserinfopolicyvalue-enum) |  |
| **BlockUserInfoVisibilityInSharePoint** | [TenantBrowseUserInfoPolicyValue](#tenantbrowseuserinfopolicyvalue-enum) |  |
| **BonusStorageQuotaMB** | long |  |
| **BusinessConnectivityServiceDisabled** | bool |  |
| **ClassicPagesRestrictMode** | bool |  |
| **CommentsOnFilesDisabled** | bool |  |
| **CommentsOnListItemsDisabled** | bool |  |
| **CommentsOnSitePagesDisabled** | bool |  |
| **CompatibilityRange** | string |  |
| **ConditionalAccessPolicy** | [SPOConditionalAccessPolicyType](#spoconditionalaccesspolicytype-enum) |  |
| **ConditionalAccessPolicyErrorHelpLink** | string |  |
| **ContentSecurityPolicyConfigSynced** | bool |  |
| **ContentSecurityPolicyEnforcement** | bool |  |
| **ContentTypeSyncSiteTemplatesList** | IEnumerable<string> |  |
| **CopilotSearchOptIn** | bool |  |
| **CoreAnyoneSharingLinkMaxExpirationInDays** | int |  |
| **CoreAnyoneSharingLinkRecommendedExpirationInDays** | int |  |
| **CoreBlockGuestsAsSiteAdmin** | SharingState |  |
| **CoreDefaultLinkToExistingAccess** | bool |  |
| **CoreDefaultShareLinkRole** | Role |  |
| **CoreDefaultShareLinkScope** | SharingScope |  |
| **CoreLoopDefaultSharingLinkRole** | Role |  |
| **CoreLoopDefaultSharingLinkScope** | SharingScope |  |
| **CoreLoopSharingCapability** | [SharingCapabilities](#sharingcapabilities-enum) |  |
| **CoreOrganizationSharingLinkMaxExpirationInDays** | int |  |
| **CoreOrganizationSharingLinkRecommendedExpirationInDays** | int |  |
| **CoreRequestFilesLinkEnabled** | bool |  |
| **CoreRequestFilesLinkExpirationInDays** | int |  |
| **CoreSharingCapability** | [SharingCapabilities](#sharingcapabilities-enum) |  |
| **CustomizedExternalSharingServiceUrl** | string |  |
| **CustomScriptsRestrictMode** | bool |  |
| **DataverseUsageConsentEnabled** | bool |  |
| **DefaultContentCenterSite** | [SiteInfoForSitePicker](#siteinfoforsitepicker-class) |  |
| **DefaultLanguageForSiteCreation** | string |  |
| **DefaultLinkPermission** | [SharingPermissionType](#sharingpermissiontype-enum) |  |
| **DefaultODBMode** | string |  |
| **DefaultSharingLinkType** | [SharingLinkType](#sharinglinktype-enum) |  |
| **DelayContentSecurityPolicyEnforcement** | bool |  |
| **DelayDenyAddAndCustomizePagesEnforcement** | bool |  |
| **DelayDenyAddAndCustomizePagesEnforcementOnClassicPublishingSites** | bool |  |
| **DelegateRestrictedAccessControlConfiguration** | bool |  |
| **DelegateRestrictedContentDiscoveryConfiguration** | bool |  |
| **DenySelectSecurityGroupsInSPSitesList** | IList<string> |  |
| **DenySelectSGsInODBListInTenant** | IList<string> |  |
| **DisableAddToOneDrive** | bool |  |
| **DisableBackToClassic** | bool |  |
| **DisableCustomAppAuthentication** | bool |  |
| **DisabledAdaptiveCardExtensionIds** | Guid[] |  |
| **DisabledModernListTemplateIds** | Guid[] |  |
| **DisableDocumentLibraryDefaultLabeling** | bool |  |
| **DisabledWebPartIds** | Guid[] |  |
| **DisableOutlookPSTVersionTrimming** | bool |  |
| **DisablePersonalListCreation** | bool |  |
| **DisableReportProblemDialog** | bool |  |
| **DisableSharePointStoreAccess** | bool |  |
| **DisableSpacesActivation** | bool |  |
| **DisableSpfxTopBottomPlaceholdersInElevatedContent** | bool |  |
| **DisableTeamsMeetingRecordingDeletedNotification** | bool |  |
| **DisableVivaConnectionsAnalytics** | bool |  |
| **DisallowInfectedFileDownload** | bool |  |
| **DisplayNamesOfFileViewers** | bool |  |
| **DisplayNamesOfFileViewersInSpo** | bool |  |
| **DisplayStartASiteOption** | bool |  |
| **DocumentUnderstandingEnabled** | bool |  |
| **DocumentUnderstandingEnabledInContentCenter** | SyntexSiteScopeContentCenterMode |  |
| **DocumentUnderstandingSiteInfoList** | IEnumerable<[SiteInfoForSitePicker](#siteinfoforsitepicker-class)> |  |
| **DocumentUnderstandingSiteList** | IEnumerable<Guid> |  |
| **DocumentUnderstandingSiteListFileName** | string |  |
| **EmailAttestationEnabled** | bool |  |
| **EmailAttestationReAuthDays** | int |  |
| **EmailAttestationRequired** | bool |  |
| **EnableAgentWorkerSharingDisclaimer** | bool |  |
| **EnableAIPIntegration** | bool |  |
| **EnableAutoExpirationVersionTrim** | bool |  |
| **EnableAutoNewsDigest** | bool |  |
| **EnableAzureADB2BIntegration** | bool |  |
| **EnabledFlightAllowAADB2BSkipCheckingOTP** | bool |  |
| **EnableDirectToCustomerBilling** | bool |  |
| **EnableDiscoverableByOrganizationForVideos** | bool |  |
| **EnableGuestSignInAcceleration** | bool |  |
| **EnableMediaReactions** | bool |  |
| **EnableMinimumVersionRequirement** | bool |  |
| **EnableMipSiteLabel** | bool |  |
| **EnableNotificationsSubscriptions** | bool |  |
| **EnablePromotedFileHandlers** | bool |  |
| **EnableRestrictedAccessControl** | bool |  |
| **EnableSensitivityLabelForOneNote** | bool |  |
| **EnableSensitivityLabelForPDF** | bool |  |
| **EnableSensitivityLabelForVideoFiles** | bool |  |
| **EnableSiteArchive** | bool |  |
| **EnableTenantRestrictionsInsights** | bool |  |
| **EnforceRequestDigest** | bool |  |
| **ESignatureAppList** | IEnumerable<string> |  |
| **ESignatureEnabled** | bool |  |
| **ESignatureSiteInfoList** | IEnumerable<[SiteInfoForSitePicker](#siteinfoforsitepicker-class)> |  |
| **ESignatureSiteList** | IEnumerable<Guid> |  |
| **ESignatureSiteListFileName** | string |  |
| **ESignatureThirdPartyProviderInfoList** | IEnumerable<string> |  |
| **ESignatureThirdPartyProviderList** | IEnumerable<string> |  |
| **ESignatureThirdPartyProviderListFileName** | string |  |
| **ExcludedBlockDownloadGroupIds** | Guid[] |  |
| **ExcludedFileExtensionsForSyncClient** | IList<string> |  |
| **ExemptNativeUsersFromTenantLevelRestricedAccessControl** | bool |  |
| **ExpireVersionsAfterDays** | int |  |
| **ExtendPermissionsToUnprotectedFiles** | bool |  |
| **ExternalServicesEnabled** | bool |  |
| **ExternalUserExpirationRequired** | bool |  |
| **ExternalUserExpireInDays** | int |  |
| **FileAnonymousLinkType** | AnonymousLinkType |  |
| **FilePickerExternalImageSearchEnabled** | bool |  |
| **FilePreviewAllowedDomainList** | string |  |
| **FileVersionPolicyXml** | string |  |
| **FolderAnonymousLinkType** | AnonymousLinkType |  |
| **GuestSharingGroupAllowListInTenant** | string |  |
| **GuestSharingGroupAllowListInTenantByGroupId** | IList<string> |  |
| **GuestSharingGroupAllowListInTenantByPrincipalIdentity** | IList<string> |  |
| **HardDeprecationRPSEnabled** | bool |  |
| **HasAdminCompletedCUConfiguration** | bool |  |
| **HasIntelligentContentServicesCapability** | bool |  |
| **HasTopicExperiencesCapability** | bool |  |
| **HideDefaultThemes** | bool |  |
| **HideSyncButtonOnDocLib** | bool |  |
| **HideSyncButtonOnODB** | bool |  |
| **IBImplicitGroupBased** | bool |  |
| **ImageTaggingOption** | [ImageTaggingChoice](#imagetaggingchoice-enum) |  |
| **ImageTaggingSiteInfoList** | IEnumerable<[SiteInfoForSitePicker](#siteinfoforsitepicker-class)> |  |
| **ImageTaggingSiteList** | IEnumerable<Guid> |  |
| **ImageTaggingSiteListFileName** | string |  |
| **IncludeAtAGlanceInShareEmails** | bool |  |
| **InformationBarriersSuspension** | bool |  |
| **IPAddressAllowList** | string |  |
| **IPAddressEnforcement** | bool |  |
| **IPAddressWACTokenLifetime** | int |  |
| **IsAppBarTemporarilyDisabled** | bool |  |
| **IsCollabMeetingNotesFluidEnabled** | bool |  |
| **IsDataAccessInCardDesignerEnabled** | bool |  |
| **IsEnableAppAuthPopUpEnabled** | bool |  |
| **IsFilePreviewDomainRestrictionEnabled** | bool |  |
| **IsFluidEnabled** | bool |  |
| **IsHubSitesMultiGeoFlightEnabled** | bool |  |
| **IsLoopEnabled** | bool |  |
| **IsMnAFlightEnabled** | bool |  |
| **IsMultiGeo** | bool |  |
| **IsMultipleHomeSitesFlightEnabled** | bool |  |
| **IsMultipleVivaConnectionsFlightEnabled** | bool |  |
| **IsOnlyCertifiedAppsAllowed** | bool |  |
| **IsSelfServiceContainerTypeManagementEnabled** | bool |  |
| **IsTenantAdminReadOnlyAdvanceNoticeEnabled** | bool |  |
| **IsUnmanagedSyncClientForTenantRestricted** | bool |  |
| **IsUnmanagedSyncClientRestrictionFlightEnabled** | bool |  |
| **IsVivaHomeFlightEnabled** | bool |  |
| **IsVivaHomeGAFlightEnabled** | bool |  |
| **IsWBFluidEnabled** | bool |  |
| **KnowledgeAgentEnabled** | bool |  |
| **KnowledgeAgentScopeMode** | KnowledgeAgentScopeMode |  |
| **KnowledgeAgentSiteInfoList** | IEnumerable<[SiteInfoForSitePicker](#siteinfoforsitepicker-class)> |  |
| **KnowledgeAgentSiteList** | IEnumerable<Guid> |  |
| **KnowledgeAgentSiteListFileName** | string |  |
| **LabelMismatchEmailHelpLink** | string |  |
| **LegacyAuthProtocolsEnabled** | bool |  |
| **LegacyBrowserAuthProtocolsEnabled** | bool |  |
| **LimitedAccessFileType** | [SPOLimitedAccessFileType](#spolimitedaccessfiletype-enum) |  |
| **M365AdditionalStorageSPOEnabled** | bool |  |
| **M365SharePointStorageEnabled** | bool |  |
| **MachineLearningCaptureEnabled** | bool |  |
| **MajorVersionLimit** | int |  |
| **MarkAllFilesAsSensitiveByDefault** | bool |  |
| **MarkNewFilesSensitiveByDefault** | [SensitiveByDefaultState](#sensitivebydefaultstate-enum) |  |
| **MassDeleteNotificationDisabled** | bool |  |
| **MassDeleteNotificationDisabledForODB** | bool |  |
| **MassDeleteNotificationDisabledForSPO** | bool |  |
| **MaxSiteStorageQuotaMB** | long |  |
| **MediaTranscription** | [MediaTranscriptionPolicyType](#mediatranscriptionpolicytype-enum) |  |
| **MediaTranscriptionAutomaticFeatures** | [MediaTranscriptionAutomaticFeaturesPolicyType](#mediatranscriptionautomaticfeaturespolicytype-enum) |  |
| **MobileFriendlyUrlEnabledInTenant** | bool |  |
| **NewSharePointExperienceOptIn** | bool |  |
| **NoAccessRedirectUrl** | string |  |
| **NotificationsInOneDriveForBusinessEnabled** | bool |  |
| **NotificationsInSharePointEnabled** | bool |  |
| **NotifyOwnersWhenInvitationsAccepted** | bool |  |
| **NotifyOwnersWhenItemsReshared** | bool |  |
| **OCRAdminODBGroupList** | IEnumerable<Guid> |  |
| **OCRAdminODBUserList** | IEnumerable<Guid> |  |
| **OCRAdminSiteInfoList** | IEnumerable<[SiteInfoForSitePicker](#siteinfoforsitepicker-class)> |  |
| **OCRAdminSiteList** | IEnumerable<Guid> |  |
| **OCRAdminSiteListFileName** | string |  |
| **OCRComplianceODBGroupList** | IEnumerable<Guid> |  |
| **OCRComplianceODBUserList** | IEnumerable<Guid> |  |
| **OCRComplianceSiteInfoList** | IEnumerable<[SiteInfoForSitePicker](#siteinfoforsitepicker-class)> |  |
| **OCRComplianceSiteList** | IEnumerable<Guid> |  |
| **OCRComplianceSiteListFileName** | string |  |
| **OCRModeForAdminODBs** | [ObjectCharacterRecognitionMode](#objectcharacterrecognitionmode-enum) |  |
| **OCRModeForAdminSites** | [ObjectCharacterRecognitionMode](#objectcharacterrecognitionmode-enum) |  |
| **OCRModeForComplianceODBs** | [ObjectCharacterRecognitionMode](#objectcharacterrecognitionmode-enum) |  |
| **OCRModeForComplianceSites** | [ObjectCharacterRecognitionMode](#objectcharacterrecognitionmode-enum) |  |
| **ODBAccessRequests** | SharingState |  |
| **ODBMembersCanShare** | SharingState |  |
| **ODBSensitivityRefreshWindowInHours** | ushort |  |
| **ODBSharingCapability** | [SharingCapabilities](#sharingcapabilities-enum) |  |
| **ODBTranslationEnabled** | bool |  |
| **OfficeClientADALDisabled** | bool |  |
| **OneDriveAnyoneSharingLinkMaxExpirationInDays** | int |  |
| **OneDriveAnyoneSharingLinkRecommendedExpirationInDays** | int |  |
| **OneDriveBlockGuestsAsSiteAdmin** | SharingState |  |
| **OneDriveDefaultLinkToExistingAccess** | bool |  |
| **OneDriveDefaultShareLinkRole** | Role |  |
| **OneDriveDefaultShareLinkScope** | SharingScope |  |
| **OneDriveForGuestsEnabled** | bool |  |
| **OneDriveLoopDefaultSharingLinkRole** | Role |  |
| **OneDriveLoopDefaultSharingLinkScope** | SharingScope |  |
| **OneDriveLoopSharingCapability** | [SharingCapabilities](#sharingcapabilities-enum) |  |
| **OneDriveOrganizationSharingLinkMaxExpirationInDays** | int |  |
| **OneDriveOrganizationSharingLinkRecommendedExpirationInDays** | int |  |
| **OneDriveRequestFilesLinkEnabled** | bool |  |
| **OneDriveRequestFilesLinkExpirationInDays** | int |  |
| **OneDriveStorageQuota** | long |  |
| **OptOutOfGrooveBlock** | bool |  |
| **OptOutOfGrooveSoftBlock** | bool |  |
| **OrgNewsSiteUrl** | string |  |
| **OrphanedPersonalSitesRetentionPeriod** | int |  |
| **OwnerAnonymousNotification** | bool |  |
| **PermissiveBrowserFileHandlingOverride** | bool |  |
| **PrebuiltEnabled** | bool |  |
| **PrebuiltEnabledInContentCenter** | SyntexSiteScopeContentCenterMode |  |
| **PrebuiltSiteInfoList** | IEnumerable<[SiteInfoForSitePicker](#siteinfoforsitepicker-class)> |  |
| **PrebuiltSiteList** | IEnumerable<Guid> |  |
| **PrebuiltSiteListFileName** | string |  |
| **PreventExternalUsersFromResharing** | bool |  |
| **ProvisionSharedWithEveryoneFolder** | bool |  |
| **PublicCdnAllowedFileTypes** | string |  |
| **PublicCdnEnabled** | bool |  |
| **PublicCdnOrigins** | IList<string> |  |
| **RecycleBinRetentionPeriod** | int |  |
| **ReduceTempTokenLifetimeEnabled** | bool |  |
| **ReduceTempTokenLifetimeValue** | int |  |
| **RequireAcceptingAccountMatchInvitedAccount** | bool |  |
| **RequireAnonymousLinksExpireInDays** | int |  |
| **ResourceQuota** | double |  |
| **ResourceQuotaAllocated** | double |  |
| **RestrictedAccessControlForOneDriveErrorHelpLink** | string |  |
| **RestrictedAccessControlforSitesErrorHelpLink** | string |  |
| **RestrictedOneDriveLicense** | bool |  |
| **RestrictedSharePointLicense** | bool |  |
| **RestrictExternalSharing** | Guid[] |  |
| **RestrictExternalSharingForAgents** | bool |  |
| **RestrictResourceAccountAccess** | bool |  |
| **RootSiteUrl** | string |  |
| **SearchResolveExactEmailOrUPN** | bool |  |
| **SelfServiceSiteCreationDisabled** | bool |  |
| **SharePointAddInsBlocked** | bool |  |
| **SharePointAddInsDisabled** | bool |  |
| **SharingAllowedDomainList** | string |  |
| **SharingBlockedDomainList** | string |  |
| **SharingCapability** | [SharingCapabilities](#sharingcapabilities-enum) |  |
| **SharingDomainRestrictionMode** | [SharingDomainRestrictionModes](#sharingdomainrestrictionmodes-enum) |  |
| **ShowAllUsersClaim** | bool |  |
| **ShowEveryoneClaim** | bool |  |
| **ShowEveryoneExceptExternalUsersClaim** | bool |  |
| **ShowNGSCDialogForSyncOnODB** | bool |  |
| **ShowOpenInDesktopOptionForSyncedFiles** | bool |  |
| **ShowPeoplePickerGroupSuggestionsForIB** | bool |  |
| **ShowPeoplePickerSuggestionsForGuestUsers** | bool |  |
| **SignInAccelerationDomain** | string |  |
| **SiteOwnerManageLegacyServicePrincipalEnabled** | bool |  |
| **SiteOwnersCanAccessMissingContent** | bool |  |
| **SmartWikiEntryScope** | SmartWikiEntryScopeValue |  |
| **SmartWikiEntrySiteInfoList** | IEnumerable<[SiteInfoForSitePicker](#siteinfoforsitepicker-class)> |  |
| **SmartWikiEntrySiteList** | IEnumerable<Guid> |  |
| **SocialBarOnSitePagesDisabled** | bool |  |
| **SpecialCharactersStateInFileFolderNames** | [SpecialCharactersState](#specialcharactersstate-enum) |  |
| **SPJitDlpPolicyData** | SPJitDlpPolicyData |  |
| **StartASiteFormUrl** | string |  |
| **StopAlerts** | bool |  |
| **StopNew2010Workflows** | bool |  |
| **StopNew2013Workflows** | bool |  |
| **StorageQuota** | long |  |
| **StorageQuotaAllocated** | long |  |
| **StreamLaunchConfig** | int |  |
| **StreamLaunchConfigLastUpdated** | DateTime |  |
| **StreamLaunchConfigUpdateCount** | int |  |
| **SyncPrivacyProfileProperties** | bool |  |
| **SyntexBillingSubscriptionSettings** | [SyntexBillingContext](#syntexbillingcontext-class) |  |
| **SyntexInternalFeatureFlags** | IDictionary<string, bool> |  |
| **SyntexMediaAnalyticsSettings** | [SyntexPremiumFeatureSettings](#syntexpremiumfeaturesettings-class) |  |
| **SyntexPaygFeatureActivations** | IDictionary<string, string> |  |
| **SyntexPlaybackTranscriptTranslationSettings** | [SyntexPremiumFeatureSettings](#syntexpremiumfeaturesettings-class) |  |
| **SyntexPowerAppsEnvironmentsContext** | [SyntexPowerAppsEnvironmentsContext](#syntexpowerappsenvironmentscontext-class) |  |
| **TaxonomyTaggingEnabled** | bool |  |
| **TaxonomyTaggingSiteInfoList** | IEnumerable<[SiteInfoForSitePicker](#siteinfoforsitepicker-class)> |  |
| **TaxonomyTaggingSiteList** | IEnumerable<Guid> |  |
| **TaxonomyTaggingSiteListFileName** | string |  |
| **TenantDataLossPreventionQuarantineSettings** | TenantDataLossPreventionQuarantineSettings |  |
| **TlsTokenBindingPolicyValue** | [SPOTlsTokenBindingPolicyValue](#spotlstokenbindingpolicyvalue-enum) |  |
| **TranslationEnabled** | bool |  |
| **TranslationSiteInfoList** | IEnumerable<[SiteInfoForSitePicker](#siteinfoforsitepicker-class)> |  |
| **TranslationSiteList** | IEnumerable<Guid> |  |
| **TranslationSiteListFileName** | string |  |
| **UniversalAnnotationDisabled** | bool |  |
| **UnlicensedOdbActiveStorageRetentionPeriod** | int |  |
| **UnlicensedOdbSyntexBillingEnabled** | bool |  |
| **UseFindPeopleInPeoplePicker** | bool |  |
| **UsePersistentCookiesForExplorerView** | bool |  |
| **VersionPolicyFileTypeOverride** | [SPOFileVersionFileTypePolicySettings](#spofileversionfiletypepolicysettings-class)[] |  |
| **ViewersCanCommentOnMediaDisabled** | bool |  |
| **ViewInFileExplorerEnabled** | bool |  |
| **WhoCanShareAllowListInTenant** | string |  |
| **WhoCanShareAllowListInTenantByGroupId** | IList<string> |  |
| **WhoCanShareAllowListInTenantByPrincipalIdentity** | IList<string> |  |
| **Workflow2010Disabled** | bool |  |
| **Workflows2013State** | [Workflows2013State](#workflows2013state-enum) |  |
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
| **Tenant(ClientRuntimeContext context)** |  |
| **Tenant(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **ActivateApplicationBillingPolicy(string billingPolicyId)** | ClientResult<[SPOAppBillingProperties](#spoappbillingproperties-class)> |  |
| **AddBlockedPageCreationContentType(TemplateFileType contentType)** | void |  |
| **AddBrandTenantFontPackage([TenantFontPackageCreationParameters](#tenantfontpackagecreationparameters-class) tenantFontPackageCreationParams)** | [TenantFontPackage](#tenantfontpackage-class) |  |
| **AddCompanyHomeSite(string homeSiteUrl, int order, Guid[] audiences)** | ClientResult<TargetedSiteDetails> |  |
| **AddContentEventsCustomEmails(ContentEventCategory category, IList<string> customEmails)** | void |  |
| **AddHomeSite(string homeSiteUrl, int order, Guid[] audiences)** | ClientResult<TargetedSiteDetails> |  |
| **AddOrUpdateTenantIdentityMap(string[] mapItems)** | IList<string> |  |
| **AddOrUpdateTenantSingleGroupIdentityMappingItem(Guid sourceTenantCompanyId, Guid sourceGroupObjectId, Guid targetGroupObjectId, string targetGroupName, TenantIdentityMappingGroupType groupType)** | void |  |
| **AddOrUpdateTenantSingleUserIdentityMappingItem(Guid sourceTenantCompanyId, string sourceUserKey, string targetUserPuid, string targetUserUpn, string targetUserEmail, TenantIdentityMappingUserType userType)** | void |  |
| **AddPreAuthAllowDenyListItemSetting(bool allowPreAuth, string newSetting)** | void |  |
| **AddPublicCdnOrigin(string origin)** | void |  |
| **AddSdnProvider(string identifier, string license)** | void |  |
| **AddSiteDesignTask(ClientRuntimeContext context, string webUrl, Guid siteDesignId)** | [TenantSiteDesignTask](#tenantsitedesigntask-class) |  |
| **AddSiteToFileArchivePolicy(Guid policyId, string siteUrl, bool isExcluded)** | void |  |
| **AddSPOContainerRole(string ContainerId, string loginName, string roleName)** | void |  |
| **AddSPORestrictedSearchAllowedList(IList<string> siteUrls)** | void |  |
| **AddSPOServicePrioritizationAppRegistration(Guid appId, Guid policyId, int quotaMultiplier)** | void |  |
| **AddTenantCdnOrigin([SPOTenantCdnType](#spotenantcdntype-enum) cdnType, string originUrl)** | void |  |
| **AddTenantOdbFeature(IList<string> userPrincipleNames, FeatureScope scope, IList<Guid> featureIds)** | ClientObjectList<[SPOTenantOdbFeature](#spotenantodbfeature-class)> |  |
| **AddTenantSingleUserOdbFeature(string userPrincipleName, FeatureScope scope, IList<Guid> featureIds)** | ClientObjectList<[SPOTenantOdbFeature](#spotenantodbfeature-class)> |  |
| **AddTenantTheme(string name, string themeJson)** | ClientResult<bool> |  |
| **AddTenantThemeAdvanced(string name, string themeJson, bool shouldParseColorPair)** | ClientResult<bool> |  |
| **AddToOrgAssetsLibAndCdn([SPOTenantCdnType](#spotenantcdntype-enum) cdnType, string libUrl, string thumbnailUrl)** | void |  |
| **AddToOrgAssetsLibAndCdnV2([SPOTenantCdnType](#spotenantcdntype-enum) cdnType, string libUrl, string thumbnailUrl, OrgAssetType orgAssetType, bool defaultOriginAdded)** | void |  |
| **AddToOrgAssetsLibAndCdnWithType([SPOTenantCdnType](#spotenantcdntype-enum) cdnType, string libUrl, string thumbnailUrl, OrgAssetType orgAssetType)** | void |  |
| **AddToOrgAssetsLibWithConfig([SPOTenantCdnType](#spotenantcdntype-enum) cdnType, string libUrl, string thumbnailUrl, OrgAssetType orgAssetType, bool defaultOriginAdded, OrgAssetsLibraryConfigParam configParam)** | void |  |
| **ApplyBrandFontPackageById(Guid fontPackageID, string targetWebUrl)** | void |  |
| **ApplyListDesign(string webUrl, Guid listDesignId)** | ClientObjectList<[TenantSiteScriptActionResult](#tenantsitescriptactionresult-class)> |  |
| **ApplySiteDesign(string webUrl, Guid siteDesignId)** | ClientObjectList<[TenantSiteScriptActionResult](#tenantsitescriptactionresult-class)> |  |
| **ApplySPOContainerTypeFileVersionPolicy(Guid containerTypeId, [SPOFileVersionPolicySettings](#spofileversionpolicysettings-class) versionPolicy, IList<TenantApplyFileVersionPolicyRequestAction> requestActions)** | [SpoOperation](#spooperation-class) |  |
| **ApplyTenantFileVersionPolicy([SPOFileVersionPolicySettings](#spofileversionpolicysettings-class) versionPolicy, IList<TenantApplyFileVersionPolicyRequestAction> tenantApplyFileVersionPolicyRequestActions)** | [SpoOperation](#spooperation-class) |  |
| **ArchiveSiteById(Guid siteId)** | [SpoOperation](#spooperation-class) |  |
| **ArchiveSiteByUrl(string siteUrl)** | [SpoOperation](#spooperation-class) |  |
| **BulkRemoveResourceAsAuthoritative(IEnumerable<Guid> siteIds)** | IEnumerable<BulkInsertOperationResult> |  |
| **BulkSetResourceAsAuthoritative(IEnumerable<Guid> siteIds)** | IEnumerable<BulkInsertOperationResult> |  |
| **CheckMnATenantIdentityMapCallCorrectness()** | ClientResult<MnATenantIdentityMapCallCorrectnessCheckResult> |  |
| **ClearPreAuthAllowDenyListSettings(bool shouldClearAllowList)** | void |  |
| **ConnectSiteToHubSite(string siteUrl, string hubSiteUrl)** | void |  |
| **ConnectSiteToHubSiteById(string siteUrl, Guid hubSiteId)** | void |  |
| **CopyPersonalSitePage(string sourceSiteUrl, string destinationSiteUrl, string pageName, bool deleteSourcePage)** | ClientResult<[SPSitePageCopyJobProgress](#spsitepagecopyjobprogress-class)> |  |
| **CreateApplicationBillingPolicyValidation(string applicationId)** | ClientResult<bool> |  |
| **CreateFileArchivePolicy(string policyName, string policyType, int monthsSinceLastAccessCriteria, string[] fileTypeCriteria, bool isWhatIfMode, string[] fileTypeExclusionCriteria)** | ClientResult<[SPOFileArchivePolicyInfo](#spofilearchivepolicyinfo-class)> |  |
| **CreateGroupForSite(string siteUrl, string displayName, string alias, bool isPublic, [GroupCreationParams](#groupcreationparams-class) optionalParams)** | void |  |
| **CreateListDesign([TenantListDesignCreationInfo](#tenantlistdesigncreationinfo-class) info)** | [TenantListDesign](#tenantlistdesign-class) |  |
| **CreatePortalLaunchWaves(string portalLaunchWaveSetupString, bool isWhatIf, bool isTesting, bool changeConfirmed)** | [SPOPortalLaunchValidationResult](#spoportallaunchvalidationresult-class) |  |
| **CreateSite([SiteCreationProperties](#sitecreationproperties-class) siteCreationProperties)** | [SpoOperation](#spooperation-class) |  |
| **CreateSiteDesign([TenantSiteDesignCreationInfo](#tenantsitedesigncreationinfo-class) info)** | [TenantSiteDesign](#tenantsitedesign-class) |  |
| **CreateSiteScript([TenantSiteScriptCreationInfo](#tenantsitescriptcreationinfo-class) info)** | [TenantSiteScript](#tenantsitescript-class) |  |
| **CreateSiteScriptPackage([TenantSiteScriptCreationInfo](#tenantsitescriptcreationinfo-class) info)** | [TenantSiteScript](#tenantsitescript-class) |  |
| **CreateSiteSharingReportJobForTenantAdmin(string siteUrl, string reportWebUrl, string reportFolderUrl)** | ClientResult<string> |  |
| **CreateTenantCdnDefaultOrigins([SPOTenantCdnType](#spotenantcdntype-enum) cdnType)** | void |  |
| **DeactivateBrandCenterFeatures()** | void |  |
| **DecodeClaim(string identifier)** | ClientResult<string> |  |
| **DecodeClaims(IList<string> claims)** | IList<string> |  |
| **DeleteSiteDesign(Guid id)** | void |  |
| **DeleteSiteScript(Guid id)** | void |  |
| **DeleteSPOContainerTypeById(Guid containerTypeId)** | void |  |
| **DeleteSPOServicePrioritizationAppRegistration(Guid appId)** | void |  |
| **DeleteSPOServicePrioritizationAppRegistrationsByPolicy(Guid policyId)** | ClientResult<int> |  |
| **DeleteTenantTheme(string name)** | void |  |
| **DisableSpacesActivationOnSite(string siteUrl, bool disable)** | void |  |
| **DisconnectSiteFromHubSite(string siteUrl)** | void |  |
| **EnableCommunicationSite(string siteUrl, Guid designPackageId)** | ClientResult<string> |  |
| **EncodeClaim(string identifier)** | ClientResult<string> |  |
| **EncodeClaims(IList<string> identifiers)** | IList<string> |  |
| **ExportCSVFile(int timeZoneId)** | ClientResult<string> |  |
| **GetAllDeletedPersonalSitesPropertiesAllVersions(int startIndex)** | [SPODeletedSitePropertiesEnumerable](#spodeletedsitepropertiesenumerable-class) |  |
| **GetAllGlobalThemes()** | ClientObjectList<[ThemeProperties](#themeproperties-class)> |  |
| **GetAllOutOfBoxSiteTemplateSettings()** | IList<[TenantOutOfBoxSiteTemplateSettings](#tenantoutofboxsitetemplatesettings-class)> |  |
| **GetAllPortalLaunchWaves()** | ClientResult<string> |  |
| **GetAllSPOContainersFromAdminList([SPOContainerQueryParams](#spocontainerqueryparams-class) queryParams)** | ClientResult<[SPContainerCollection](#spcontainercollection-class)> |  |
| **GetAllTenantThemes()** | ClientObjectList<[ThemeProperties](#themeproperties-class)> |  |
| **GetAppErrors(Guid productId, DateTime timeStart, DateTime timeEnd)** | ClientObjectList<[AppErrorEntry](#apperrorentry-class)> |  |
| **GetAppInfoByName(string name)** | ClientObjectList<[AppInfo](#appinfo-class)> |  |
| **GetAppInfoByProductId(Guid productId)** | ClientObjectList<[AppInfo](#appinfo-class)> |  |
| **GetAuthoritativeResources()** | IEnumerable<AuthoritativeResourceProperties> |  |
| **GetBaselineSecurityModePreAuthSettings()** | ClientResult<string> |  |
| **GetBillingPolicyIdForApp(Guid applicationId)** | ClientResult<string> |  |
| **GetBlockedPageCreationContentTypes()** | IList<TemplateFileType> |  |
| **GetBrandTenantFontPackageById(Guid fontPackageID)** | [TenantFontPackage](#tenantfontpackage-class) |  |
| **GetBrandTenantFontPackages()** | ClientObjectList<[TenantFontPackage](#tenantfontpackage-class)> |  |
| **GetContainerTypeExists([SPContainerTypeBillingClassification](#spcontainertypebillingclassification-enum) billingType)** | ClientResult<bool> |  |
| **GetContentEventCategories()** | IList<string> |  |
| **GetContentEventsCustomEmails(ContentEventCategory category)** | IList<SPContentEventsCustomEmailProperty> |  |
| **GetContentSecurityPolicy()** | [SPOContentSecurityPolicyConfiguration](#spocontentsecuritypolicyconfiguration-class) |  |
| **GetCopilotPromoOptInStatus()** | ClientResult<bool> |  |
| **GetCustomCdnSiteCollectionApps(string siteUrl)** | ClientObjectList<[CustomCdnSiteCollectionAppInfo](#customcdnsitecollectionappinfo-class)> |  |
| **GetCustomCdnTenantApps()** | ClientObjectList<[CustomCdnTenantAppInfo](#customcdntenantappinfo-class)> |  |
| **GetCustomFontsMinorVersion(string libUrl)** | ClientResult<int> |  |
| **GetDeletedPersonalSitePropertiesAllVersions(string url)** | [SPODeletedSitePropertiesEnumerable](#spodeletedsitepropertiesenumerable-class) |  |
| **GetDeletedSiteProperties(int startIndex)** | [SPODeletedSitePropertiesEnumerable](#spodeletedsitepropertiesenumerable-class) |  |
| **GetDeletedSitePropertiesByUrl(string siteUrl)** | [DeletedSiteProperties](#deletedsiteproperties-class) |  |
| **GetDeletedSitePropertiesFromSharePoint(string startIndex)** | [SPODeletedSitePropertiesEnumerable](#spodeletedsitepropertiesenumerable-class) |  |
| **GetFileArchivePolicies(Guid policyId)** | ClientResult<[SPOFileArchivePolicyInfo](#spofilearchivepolicyinfo-class)[]> |  |
| **GetFileArchivePolicyReports(Guid policyId)** | ClientResult<[SPOFileArchivePolicyReportInfo](#spofilearchivepolicyreportinfo-class)[]> |  |
| **GetFileArchivePolicySites(Guid policyId)** | ClientResult<[SPOFileArchivePolicySiteInfo](#spofilearchivepolicysiteinfo-class)[]> |  |
| **GetFileRequestBrandingProfiles()** | ClientResult<FileRequestBrandingAssetConfig> |  |
| **GetFileSensitivityLabelInfo(string fileUrl)** | [FileSensitivityLabelInfo](#filesensitivitylabelinfo-class) |  |
| **GetFileVersionBatchDeleteJobProgress(string siteUrl)** | ClientResult<string> |  |
| **GetFileVersionBatchDeleteJobProgressForLibrary(string siteUrl, [SPOListParameters](#spolistparameters-class) listParams)** | ClientResult<[SPOFileVersionBatchDeleteJobProgress](#spofileversionbatchdeletejobprogress-class)> |  |
| **GetFileVersionExpirationReportJobProgress(string siteUrl, string reportUrl)** | ClientResult<string> |  |
| **GetFileVersionExpirationReportJobProgressForLibrary(string siteUrl, [SPOListParameters](#spolistparameters-class) listParams, string reportUrl)** | ClientResult<[SPOFileVersionExpirationReportJobProgress](#spofileversionexpirationreportjobprogress-class)> |  |
| **GetFileVersionPolicyForLibrary(string siteUrl, [SPOListParameters](#spolistparameters-class) listParams)** | ClientResult<[SPOFileVersionPolicySettings](#spofileversionpolicysettings-class)> |  |
| **GetGlobalTheme(string name)** | [ThemeProperties](#themeproperties-class) |  |
| **GetHiddenBuiltInDesignPackages(ClientRuntimeContext context)** | ClientResult<DesignPackageType> |  |
| **GetHomeSites()** | IList<HomeSitesDetails> |  |
| **GetHomeSitesDetails()** | IList<HomeSitesDetails> |  |
| **GetHubSitePropertiesById(Guid hubSiteId)** | [HubSiteProperties](#hubsiteproperties-class) |  |
| **GetHubSitePropertiesByUrl(string siteUrl)** | [HubSiteProperties](#hubsiteproperties-class) |  |
| **GetHubSitesProperties()** | ClientObjectList<[HubSiteProperties](#hubsiteproperties-class)> |  |
| **GetIdleSessionSignOutForUnmanagedDevices()** | ClientResult<string> |  |
| **GetKnowledgeHubSite()** | ClientResult<string> |  |
| **GetLandingSites(string userId)** | IList<TargetedSiteDetails> |  |
| **GetListDesign(ClientRuntimeContext context, Guid id)** | [TenantListDesign](#tenantlistdesign-class) |  |
| **GetListDesigns()** | ClientObjectList<[TenantListDesign](#tenantlistdesign-class)> |  |
| **GetMalwareInfectedFileInfo(string fileUri)** | [SPOMalwareFile](#spomalwarefile-class) |  |
| **GetManageVersionPolicyJobProgress(string siteUrl)** | ClientResult<string> |  |
| **GetMySiteHostUrl()** | ClientResult<string> |  |
| **GetOrgAssets()** | ClientResult<OrgAssets> |  |
| **GetOrgNewsSites()** | IEnumerable<string> |  |
| **GetOrgRelationTargetGroupManagedPath(string targetMySiteHostUrl)** | ClientResult<string> |  |
| **GetOutOfBoxFontPackageSettingsString()** | ClientResult<string> |  |
| **GetOutOfBoxSiteTemplateSettings(ClientRuntimeContext context, Guid id)** | ClientResult<[TenantOutOfBoxSiteTemplateSettings](#tenantoutofboxsitetemplatesettings-class)> |  |
| **GetPersonalSiteUrl(string userPrincipalName)** | ClientResult<string> |  |
| **GetPortalLaunchWaves(string siteUrl)** | ClientResult<string> |  |
| **GetPreAuthSettings()** | ClientResult<string> |  |
| **GetRestrictedSiteCreation()** | [SPORestrictedSiteCreationConfiguration](#sporestrictedsitecreationconfiguration-class) |  |
| **GetRestrictedSiteCreationForApps()** | [SPORestrictedSiteCreationConfigurationForApps](#sporestrictedsitecreationconfigurationforapps-class) |  |
| **GetRestrictedSiteCreationForAppsBySiteType(RestrictedSiteCreationSiteType siteType)** | IList<Guid> |  |
| **GetRestrictedSiteCreationForSiteType(RestrictedSiteCreationSiteType siteType)** | ClientResult<string> |  |
| **GetRootSiteUrl()** | ClientResult<string> |  |
| **GetSharePointSettingData([SharePointTenantSettingCategory](#sharepointtenantsettingcategory-enum) category)** | IList<[SettingDataProperty](#settingdataproperty-class)> |  |
| **GetSiteByUrl(string url)** | Site |  |
| **GetSiteDesign(ClientRuntimeContext context, Guid id)** | [TenantSiteDesign](#tenantsitedesign-class) |  |
| **GetSiteDesignRights(ClientRuntimeContext context, Guid id)** | ClientObjectList<[TenantSiteDesignPrincipal](#tenantsitedesignprincipal-class)> |  |
| **GetSiteDesignRun(string webUrl, Guid siteDesignId)** | ClientObjectList<[TenantSiteDesignRun](#tenantsitedesignrun-class)> |  |
| **GetSiteDesignRunStatus(Guid siteId, Guid webId, Guid runId)** | ClientObjectList<[TenantSiteScriptActionStatus](#tenantsitescriptactionstatus-class)> |  |
| **GetSiteDesigns()** | ClientObjectList<[TenantSiteDesign](#tenantsitedesign-class)> |  |
| **GetSiteDesignTask(ClientRuntimeContext context, Guid id)** | [TenantSiteDesignTask](#tenantsitedesigntask-class) |  |
| **GetSiteDesignTasks(string webUrl)** | ClientObjectList<[TenantSiteDesignTask](#tenantsitedesigntask-class)> |  |
| **GetSitePageCopyJobProgress(string destinationSiteUrl, Guid workItemId)** | ClientResult<[SPSitePageCopyJobProgress](#spsitepagecopyjobprogress-class)> |  |
| **GetSiteProperties(int startIndex, bool includeDetail)** | [SPOSitePropertiesEnumerable](#spositepropertiesenumerable-class) |  |
| **GetSitePropertiesByFilter(string filter, int startIndex, bool includeDetail)** | [SPOSitePropertiesEnumerable](#spositepropertiesenumerable-class) |  |
| **GetSitePropertiesBySiteId(Guid siteId, bool includeDetail)** | [SiteProperties](#siteproperties-class) |  |
| **GetSitePropertiesByUrl(string url, bool includeDetail)** | [SiteProperties](#siteproperties-class) |  |
| **GetSitePropertiesFromSharePoint(string startIndex, bool includeDetail)** | [SPOSitePropertiesEnumerable](#spositepropertiesenumerable-class) |  |
| **GetSitePropertiesFromSharePointByFilter(string filter, string startIndex, bool includeDetail)** | [SPOSitePropertiesEnumerable](#spositepropertiesenumerable-class) |  |
| **GetSitePropertiesFromSharePointByFilters([SPOSitePropertiesEnumerableFilter](#spositepropertiesenumerablefilter-class) speFilter)** | [SPOSitePropertiesEnumerable](#spositepropertiesenumerable-class) |  |
| **GetSiteScript(ClientRuntimeContext context, Guid id)** | [TenantSiteScript](#tenantsitescript-class) |  |
| **GetSiteScriptFromList(ClientRuntimeContext context, string listUrl)** | ClientResult<string> |  |
| **GetSiteScriptFromSite(string webUrl, [TenantSiteScriptSerializationInfo](#tenantsitescriptserializationinfo-class) info)** | ClientResult<[TenantSiteScriptSerializationResult](#tenantsitescriptserializationresult-class)> |  |
| **GetSiteScriptPackageFile(Guid id)** | ClientResult<Stream> |  |
| **GetSiteScriptPackageFromSite(string webUrl, [TenantSiteScriptSerializationInfo](#tenantsitescriptserializationinfo-class) info)** | ClientResult<[TenantSiteScriptSerializationResult](#tenantsitescriptserializationresult-class)> |  |
| **GetSiteScripts()** | ClientObjectList<[TenantSiteScript](#tenantsitescript-class)> |  |
| **GetSortedSPOContainersByApplicationId(Guid owningApplicationId, bool ascending, bool paged, string pagingToken, [SPContainerArchiveStatusFilterProperties](#spcontainerarchivestatusfilterproperties-enum) archiveStatus)** | ClientResult<[SPContainerCollection](#spcontainercollection-class)> |  |
| **GetSPHSiteUrl()** | ClientResult<string> |  |
| **GetSPOAllWebTemplates(string cultureName, int compatibilityLevel)** | [SPOTenantWebTemplateCollection](#spotenantwebtemplatecollection-class) |  |
| **GetSPOAppBillingPolicies()** | IList<[SPOAppBillingProperties](#spoappbillingproperties-class)> |  |
| **GetSPOContainerByContainerId(string containerId)** | ClientResult<[SPContainerProperties](#spcontainerproperties-class)> |  |
| **GetSPOContainerByContainerSiteUrl(string containerSiteUrl)** | ClientResult<[SPContainerProperties](#spcontainerproperties-class)> |  |
| **GetSPOContainersByApplicationId(Guid owningApplicationId, bool paged, string pagingToken, [SPContainerArchiveStatusFilterProperties](#spcontainerarchivestatusfilterproperties-enum) archiveStatus)** | ClientResult<[SPContainerCollection](#spcontainercollection-class)> |  |
| **GetSPOContainerTypeById(Guid containerTypeId, [SPContainerTypeTenantType](#spcontainertypetenanttype-enum) containerTenantType)** | ClientResult<[SPContainerTypeProperties](#spcontainertypeproperties-class)> |  |
| **GetSPOContainerTypeConfigurationByContainerTypeId(Guid containerTypeId)** | ClientResult<[SPContainerTypeConfigurationProperties](#spcontainertypeconfigurationproperties-class)> |  |
| **GetSPOContainerTypeFileVersionPolicyJobImpact(Guid containerTypeId, [SPOFileVersionPolicySettings](#spofileversionpolicysettings-class) versionPolicy)** | ClientResult<[SPOTenantVersionPolicyImpact](#spotenantversionpolicyimpact-class)> |  |
| **GetSPOContainerTypeFileVersionPolicyJobProgress(Guid containerTypeId)** | ClientResult<string> |  |
| **GetSPOContainerTypes([SPContainerTypeTenantType](#spcontainertypetenanttype-enum) containerTenantType)** | IList<[SPContainerTypeProperties](#spcontainertypeproperties-class)> |  |
| **GetSPOCopilotPromoUsageStatistics()** | ClientResult<[SPOCopilotPromoUsage](#spocopilotpromousage-class)> |  |
| **GetSPOCrossTenantContentMoveState(MnAWorkManagerContentType workManagerContentType, string partnerHostUrl, string sourceContentKey, Guid siteMoveId, int mnAMoveState, int mnAMoveDirection, uint limit, DateTime moveStartTime, DateTime moveEndTime, OrgRelationRole partnerRole)** | ClientResult<string> |  |
| **GetSPOCrossTenantLongFilePathsForSiteRename(string oldUrl, string newUrl)** | IList<string> |  |
| **GetSPODeletedContainers()** | IList<[SPDeletedContainerProperties](#spdeletedcontainerproperties-class)> |  |
| **GetSPORestrictedSearchAllowedList()** | IList<string> |  |
| **GetSPORestrictedSearchMode()** | ClientResult<[RestrictedSearchMode](#restrictedsearchmode-enum)> |  |
| **GetSPOServicePrioritizationAppRegistrations()** | ClientResult<[SPOServicePrioritizationAppRegistrations](#sposerviceprioritizationappregistrations-class)> |  |
| **GetSPOServicePrioritizationAppRegistrationsByPolicy(Guid policyId)** | ClientResult<[SPOServicePrioritizationAppRegistrations](#sposerviceprioritizationappregistrations-class)> |  |
| **GetSPOServicePrioritizationBillingPayload(string billingPolicyId, Guid azureSubscriptionId, string resourceGroup, string azureRegion, string friendlyName)** | ClientResult<[SPOServicePrioritizationBillingPayload](#sposerviceprioritizationbillingpayload-class)> |  |
| **GetSPOServicePrioritizationBillingPolicies()** | IList<[SPOServicePrioritizationPolicyFromTenantStore](#sposerviceprioritizationpolicyfromtenantstore-class)> |  |
| **GetSPOStructuralNavigationCacheSiteState(string siteUrl)** | ClientResult<bool> |  |
| **GetSPOStructuralNavigationCacheWebState(string webUrl)** | ClientResult<bool> |  |
| **GetSPOSyntexApplications()** | IList<[SPSyntexApplicationProperties](#spsyntexapplicationproperties-class)> |  |
| **GetSPOSyntexConsumingApplications(Guid owningApplicationId, Guid applicationId)** | ClientResult<[SPSyntexApplicationProperties](#spsyntexapplicationproperties-class)> |  |
| **GetSPOTenantAllWebTemplates()** | [SPOTenantWebTemplateCollection](#spotenantwebtemplatecollection-class) |  |
| **GetSPOTenantOrgRelationAll()** | ClientResult<string> |  |
| **GetSPOTenantOrgRelationByPartner(string partnerMySiteHostUrl)** | ClientResult<string> |  |
| **GetSPOTenantOrgRelationByScenario(OrgRelationScenario scenario, OrgRelationRole partnerRole)** | ClientResult<string> |  |
| **GetSPOTenantSiteUserInvitations(string siteUrl, string emailAddress)** | ClientObjectList<[SPOTenantSiteUserInvitation](#spotenantsiteuserinvitation-class)> |  |
| **GetSPOTenantWebTemplates(uint localeId, int compatibilityLevel)** | [SPOTenantWebTemplateCollection](#spotenantwebtemplatecollection-class) |  |
| **GetSPOWebTemplatesAllowedForArchiving()** | [SPOTenantWebTemplateCollection](#spotenantwebtemplatecollection-class) |  |
| **GetSPSitePages(string siteUrl)** | IList<[SPSitePage](#spsitepage-class)> |  |
| **GetTargetedSitesDetails()** | IList<TargetedSiteDetails> |  |
| **GetTargetedSitesDetailsByUserId(string userId)** | IList<TargetedSiteDetails> |  |
| **GetTenantApplyFileVersionPolicyJobProgress()** | ClientResult<string> |  |
| **GetTenantCdnEnabled([SPOTenantCdnType](#spotenantcdntype-enum) cdnType)** | ClientResult<bool> |  |
| **GetTenantCdnOrigins([SPOTenantCdnType](#spotenantcdntype-enum) cdnType)** | IList<string> |  |
| **GetTenantCdnPolicies([SPOTenantCdnType](#spotenantcdntype-enum) cdnType)** | IList<string> |  |
| **GetTenantGroupIdentityMappingItem(TenantIdentityMappingGroupField field, string value)** | ClientObjectList<[SPOTenantGroupIdentityMapping](#spotenantgroupidentitymapping-class)> |  |
| **GetTenantInstances()** | ClientObjectList<[SPOTenantInstance](#spotenantinstance-class)> |  |
| **GetTenantTheme(string name)** | [ThemeProperties](#themeproperties-class) |  |
| **GetTenantUserIdentityMappingItem(TenantIdentityMappingUserField field, string value)** | ClientObjectList<[SPOTenantUserIdentityMapping](#spotenantuseridentitymapping-class)> |  |
| **GetUseGraphUrlSettings()** | ClientResult<string> |  |
| **GetUserMigrationProperties(string userPrincipalName)** | [UserMigrationProperties](#usermigrationproperties-class) |  |
| **GetUserMigrationPropertiesByFilter([UserMigrationPropertiesEnumerableFilter](#usermigrationpropertiesenumerablefilter-class) userMigrationPropertiesEnumerableFilter)** | [UserMigrationPropertiesEnumerable](#usermigrationpropertiesenumerable-class) |  |
| **GetVersionPolicyForDocLibsJobProgress(string siteUrl)** | ClientResult<string> |  |
| **GetVersionPolicyImpact([SPOFileVersionPolicySettings](#spofileversionpolicysettings-class) versionPolicy)** | ClientResult<[SPOTenantVersionPolicyImpact](#spotenantversionpolicyimpact-class)> |  |
| **GetVivaConnectionsLicense()** | ClientResult<VivaConnectionsLicense> |  |
| **GrantHubSiteRights(string hubSiteUrl, string[] principals, [SPOHubSiteUserRights](#spohubsiteuserrights-enum) grantedRights)** | [HubSiteProperties](#hubsiteproperties-class) |  |
| **GrantHubSiteRightsById(Guid hubSiteId, string[] principals, [SPOHubSiteUserRights](#spohubsiteuserrights-enum) grantedRights)** | [HubSiteProperties](#hubsiteproperties-class) |  |
| **GrantSiteDesignRights(Guid id, string[] principalNames, [TenantSiteDesignPrincipalRights](#tenantsitedesignprincipalrights-enum) grantedRights)** | void |  |
| **IncrementCustomFontsMinorVersion(string libUrl)** | void |  |
| **IsCustomFontsOAuthEnabled()** | ClientResult<bool> |  |
| **IsDraftModeForCompanyPortalSiteEnabled()** | ClientResult<bool> |  |
| **IsMnACmdletCorrectnessCheckEnabled()** | ClientResult<bool> |  |
| **IsMnALicensingEnabledForTenant(MnALicenseType licenseType, string partnerMySiteHostUrl)** | ClientResult<bool> |  |
| **IsMnALicensingEnabledForUser(string sourceUserUPN, string targetUserUPN, string partnerMySiteHostUrl)** | ClientResult<MnAUserLicenseCheckResult> |  |
| **IsMnALicensingFlightEnabled()** | ClientResult<bool> |  |
| **IsMnARefactoringFlightEnabled(MnAWorkManagerContentType workManagerContentType)** | ClientResult<bool> |  |
| **IsOfficeFontLibraryOrgAssetFlightEnabled(OrgAssetType orgAssetType)** | void |  |
| **IsTenantReadyForIdentityChange()** | ClientResult<bool> |  |
| **IsValidCommSite(string spSiteUrl)** | ClientResult<bool> |  |
| **IsVivaConnectionsDefaultStartForCompanyPortalSiteEnabled()** | ClientResult<bool> |  |
| **LogCustomFontsLargeUpload(int numCatalogs, int numFonts, int totalExpectedFiles)** | void |  |
| **LogSharePointEmbeddedClientLog([SharePointEmbeddedClientLogProperties](#sharepointembeddedclientlogproperties-class) logProperties)** | void |  |
| **MnAGroupConnectedPreValidation(string sourceGroupObjectId, string targetGroupAlias, string partnerMySiteHostUrl)** | ClientResult<MnAGroupConnectedPreValidationCheckResult> |  |
| **NewFileVersionBatchDeleteJob(string siteUrl, FileVersionBatchDeleteParameters batchDeleteParams)** | [SpoOperation](#spooperation-class) |  |
| **NewFileVersionBatchDeleteJobForLibrary(string siteUrl, [SPOListParameters](#spolistparameters-class) listParams, FileVersionBatchDeleteParameters batchDeleteParams)** | [SpoOperation](#spooperation-class) |  |
| **NewFileVersionExpirationReportJob(string siteUrl, string reportUrl)** | [SpoOperation](#spooperation-class) |  |
| **NewFileVersionExpirationReportJobForLibrary(string siteUrl, [SPOListParameters](#spolistparameters-class) listParams, string reportUrl)** | [SpoOperation](#spooperation-class) |  |
| **NewSPOContainerType([SPContainerTypeProperties](#spcontainertypeproperties-class) containerTypeProperties)** | ClientResult<[SPContainerTypeProperties](#spcontainertypeproperties-class)> |  |
| **NewSPOTenantOrgRelation(OrgRelationScenario scenario, OrgRelationRole partnerRole, string partnerMySiteHostUrl)** | void |  |
| **NewTenantApplyFileVersionPolicyJob(IList<TenantApplyFileVersionPolicyRequestAction> tenantApplyFileVersionPolicyRequestActions)** | [SpoOperation](#spooperation-class) |  |
| **PurgeSPODeletedContainerByContainerId(string containerId)** | ClientResult<bool> |  |
| **PurgeSPODeletedContainerByContainerSiteUrl(string containerSiteUrl)** | ClientResult<bool> |  |
| **RegisterHubSite(string siteUrl)** | [HubSiteProperties](#hubsiteproperties-class) |  |
| **RegisterHubSiteWithCreationInformation(string siteUrl, HubSiteCreationInformation creationInformation)** | [HubSiteProperties](#hubsiteproperties-class) |  |
| **RemoveBlockedPageCreationContentType(TemplateFileType contentType)** | void |  |
| **RemoveBrandFontFile(string fileName)** | IList<BrandFontFileDeleteResult> |  |
| **RemoveBrandFontPackageById(Guid fontPackageID)** | void |  |
| **RemoveContentEventsCustomEmails(ContentEventCategory category, IList<string> customEmails)** | void |  |
| **RemoveDeletedSite(string siteUrl)** | [SpoOperation](#spooperation-class) |  |
| **RemoveDeletedSitePreferId(string siteUrl, Guid siteId)** | [SpoOperation](#spooperation-class) |  |
| **RemoveFileArchivePolicy(Guid policyId)** | void |  |
| **RemoveFileRequestBrandingProfile(BrandingProfileType profileType)** | void |  |
| **RemoveFileTypeVersionPolicy(string[] fileTypes)** | void |  |
| **RemoveFileTypeVersionPolicyForLibrary(string siteUrl, [SPOListParameters](#spolistparameters-class) listParams, string[] fileTypes)** | [SpoOperation](#spooperation-class) |  |
| **RemoveFileVersionBatchDeleteJob(string siteUrl)** | [SpoOperation](#spooperation-class) |  |
| **RemoveFileVersionBatchDeleteJobForLibrary(string siteUrl, [SPOListParameters](#spolistparameters-class) listParams)** | [SpoOperation](#spooperation-class) |  |
| **RemoveFromOrgAssets(string libUrl, Guid listId)** | void |  |
| **RemoveFromOrgAssetsAndCdn(bool remove, [SPOTenantCdnType](#spotenantcdntype-enum) cdnType, string libUrl)** | void |  |
| **RemoveHomeSite(string homeSiteUrl)** | void |  |
| **RemoveKnowledgeHubSite()** | ClientResult<string> |  |
| **RemoveListDesign(Guid id)** | void |  |
| **RemoveOrgNewsSite(string orgNewsSiteUrl)** | ClientResult<string> |  |
| **RemovePortalLaunchWaves(string siteUrl, bool deletionConfirmed)** | [SPOPortalLaunchValidationResult](#spoportallaunchvalidationresult-class) |  |
| **RemovePreAuthAllowDenyListItemSetting(string itemId)** | void |  |
| **RemovePreviousCustomFontUpload(IList<string> majVersions, string libUrl)** | void |  |
| **RemovePublicCdnOrigin(string originId)** | void |  |
| **RemoveResourceAsAuthoritative(Guid siteId)** | void |  |
| **RemoveSdnProvider()** | void |  |
| **RemoveSite(string siteUrl)** | [SpoOperation](#spooperation-class) |  |
| **RemoveSiteDesignTask(ClientRuntimeContext context, Guid taskId)** | void |  |
| **RemoveSiteFromFileArchivePolicy(Guid policyId, string siteUrl)** | void |  |
| **RemoveSiteSharingReportJobForTenantAdmin(string siteUrl)** | ClientResult<string> |  |
| **RemoveSPHSite()** | ClientResult<string> |  |
| **RemoveSPOContainerByContainerId(string containerId)** | void |  |
| **RemoveSPOContainerByContainerSiteUrl(string containerSiteUrl)** | void |  |
| **RemoveSPOContainerRole(string ContainerId, string loginName, string roleName)** | void |  |
| **RemoveSPOContainerType([SPDeletedContainerTypeProperties](#spdeletedcontainertypeproperties-class) spDeletedContainerTypeProperties)** | void |  |
| **RemoveSPOContainerTypeFileVersionPolicyJob(Guid containerTypeId)** | [SpoOperation](#spooperation-class) |  |
| **RemoveSPORestrictedSearchAllowedList(IList<string> siteUrls)** | void |  |
| **RemoveSPOTenantOrgRelation(OrgRelationScenario scenario, OrgRelationRole partnerRole, string partnerMySiteHostUrl)** | void |  |
| **RemoveSPOTenantSiteUserInvitations(string siteUrl, string emailAddress, bool countOnly)** | ClientResult<int> |  |
| **RemoveTargetedSite(Guid siteId)** | void |  |
| **RemoveTenantApplyFileVersionPolicyJob()** | [SpoOperation](#spooperation-class) |  |
| **RemoveTenantCdnOrigin([SPOTenantCdnType](#spotenantcdntype-enum) cdnType, string originUrl)** | void |  |
| **RemoveTenantGroupIdentityMappingItem(TenantIdentityMappingGroupField field, string value)** | void |  |
| **RemoveTenantUserIdentityMappingItem(TenantIdentityMappingUserField field, string value)** | void |  |
| **RemoveVersionPolicyForDocLibsJob(string siteUrl)** | [SpoOperation](#spooperation-class) |  |
| **ReorderTargetedSites(Guid[] siteIds)** | IList<TargetedSiteDetails> |  |
| **RequestPersonalSites(string[] userIds)** | [SpoOperation](#spooperation-class) |  |
| **RestoreDeletedSite(string siteUrl)** | [SpoOperation](#spooperation-class) |  |
| **RestoreDeletedSiteById(Guid siteId)** | [SpoOperation](#spooperation-class) |  |
| **RestoreDeletedSitePreferId(string siteUrl, Guid siteId)** | [SpoOperation](#spooperation-class) |  |
| **RestoreSPODeletedContainerByContainerId(string containerId)** | ClientResult<bool> |  |
| **RestoreSPODeletedContainerByContainerSiteUrl(string containerSiteUrl)** | ClientResult<bool> |  |
| **RevokeHubSiteRights(string hubSiteUrl, string[] principals)** | [HubSiteProperties](#hubsiteproperties-class) |  |
| **RevokeHubSiteRightsById(Guid hubSiteId, string[] principals)** | [HubSiteProperties](#hubsiteproperties-class) |  |
| **RevokeSiteDesignRights(ClientRuntimeContext context, Guid id, string[] principalNames)** | void |  |
| **SaveFileRequestBrandingAssetConfig(string assetLibraryUrl, string logoFileUrl, string backgroundFileUrl, BrandingProfileType profileType)** | void |  |
| **SavePortalLaunchWaves(string portalLaunchWaveSetupString, bool isTesting, bool changeConfirmed)** | [SPOPortalLaunchValidationResult](#spoportallaunchvalidationresult-class) |  |
| **SetBaselineSecurityModePreAuthSettings(bool isDisabled, IList<string> allowList)** | void |  |
| **SetBlockDownloadFileTypePolicyData(bool blockDownloadFileTypePolicy, SPBlockDownloadFileTypeId[] typeId, Guid[] excludedBlockDownloadGroupIds)** | void |  |
| **SetBlockDownloadFileTypePolicyExclusionList(Guid[] excludedBlockDownloadGroupIds)** | void |  |
| **SetBuiltInDesignPackageVisibility(ClientRuntimeContext context, DesignPackageType designPackageType, bool isVisible)** | void |  |
| **SetCopilotPromoOptInStatus(bool copilotPromoOptInEnabled)** | void |  |
| **SetFileArchivePolicy(Guid policyId, string policyName, string policyType, bool shouldUpdateLastAccessCriteria, int monthsSinceLastAccessCriteria, string[] fileTypeCriteria, bool shouldUpdateWhatIfMode, bool isWhatIfMode, string state, string[] fileTypeExclusionCriteria)** | ClientResult<[SPOFileArchivePolicyInfo](#spofilearchivepolicyinfo-class)> |  |
| **SetFileTypeVersionPolicy(string[] fileTypes, bool isAutoTrimEnabled, int majorVersionLimit, int expireVersionsAfterDays)** | void |  |
| **SetFileVersionPolicy(bool isAutoTrimEnabled, int majorVersionLimit, int expireVersionsAfterDays)** | void |  |
| **SetFileVersionPolicyForLibrary(string siteUrl, [SPOListParameters](#spolistparameters-class) listParams, [SPOFileVersionPolicySettings](#spofileversionpolicysettings-class) versionPolicyParams)** | [SpoOperation](#spooperation-class) |  |
| **SetHideOutOfBoxFontPackages(bool value)** | void |  |
| **SetIdleSessionSignOutForUnmanagedDevices(bool enabled, TimeSpan warnAfter, TimeSpan signOutAfter)** | ClientResult<bool> |  |
| **SetKnowledgeHubSite(string knowledgeHubSiteUrl)** | ClientResult<string> |  |
| **SetOrgAssets(string libUrl, string thumbnailUrl)** | void |  |
| **SetOrgAssetsWithConfig(string libUrl, string thumbnailUrl, OrgAssetType orgAssetType, OrgAssetsLibraryConfigParam configParam)** | void |  |
| **SetOrgAssetsWithType(string libUrl, string thumbnailUrl, OrgAssetType orgAssetType)** | void |  |
| **SetOrgNewsSite(string orgNewsSiteUrl)** | ClientResult<string> |  |
| **SetPortalLaunchWaves(string siteUrl, string status, bool walkBack, bool isWhatIf, bool updateConfirmed)** | [SPOPortalLaunchValidationResult](#spoportallaunchvalidationresult-class) |  |
| **SetPreAuthIsDisabledSetting(bool isDisabled)** | void |  |
| **SetResourceAsAuthoritative(Guid siteId)** | ClientResult<AuthoritativeResourceProperties> |  |
| **SetRestrictedSiteCreation(bool shouldUpdateEnabled, bool enabled, bool shouldUpdateMode, RestrictedSiteCreationMode mode, bool shouldUpdateSiteType, RestrictedSiteCreationSiteType siteType, IList<Guid> groupIds)** | void |  |
| **SetRestrictedSiteCreationAuditOnly(bool auditOnly)** | void |  |
| **SetRestrictedSiteCreationForApps(bool shouldUpdateEnabled, bool enabled, bool shouldUpdateMode, RestrictedSiteCreationMode mode, bool shouldUpdateSiteType, RestrictedSiteCreationSiteType siteType, IList<Guid> appIds)** | void |  |
| **SetRestrictedSiteCreationForAppsAuditOnly(bool auditOnly)** | void |  |
| **SetSiteAdmin(string siteUrl, string loginName, bool isSiteAdmin)** | User |  |
| **SetSmartWikiEntrySettings(SmartWikiEntryScopeValue scope, Guid[] siteIds)** | void |  |
| **SetSPEmbeddedApplicationPermissions([SPSyntexApplicationProperties](#spsyntexapplicationproperties-class) spSyntexApplicationProperties)** | ClientResult<[SPSyntexApplicationProperties](#spsyntexapplicationproperties-class)> |  |
| **SetSPEmbeddedApplicationProperties([SPSyntexApplicationProperties](#spsyntexapplicationproperties-class) spSyntexApplicationProperties)** | ClientResult<[SPSyntexApplicationProperties](#spsyntexapplicationproperties-class)> |  |
| **SetSPHSite(string sphSiteUrl)** | ClientResult<string> |  |
| **SetSPHSiteWithConfiguration(string sphSiteUrl, HomeSiteConfigurationParam configuration)** | ClientResult<string> |  |
| **SetSPHSiteWithConfigurations(string sphSiteUrl, bool vivaConnectionsDefaultStart)** | ClientResult<string> |  |
| **SetSPOContainerProperties([SPContainerProperties](#spcontainerproperties-class) spContainerProperties)** | void |  |
| **SetSPOContainerRole(string ContainerId, string loginName, string roleName)** | void |  |
| **SetSPOContainerType([SPContainerTypeProperties](#spcontainertypeproperties-class) containerTypeProperties)** | ClientResult<[SPContainerTypeProperties](#spcontainertypeproperties-class)> |  |
| **SetSPOContainerTypeConfiguration([SPContainerTypeConfigurationProperties](#spcontainertypeconfigurationproperties-class) spContainerTypeConfigurationProperties)** | ClientResult<[SPContainerTypeConfigurationProperties](#spcontainertypeconfigurationproperties-class)> |  |
| **SetSPOCrossTenantQuota()** | void |  |
| **SetSPORestrictedSearchMode([RestrictedSearchMode](#restrictedsearchmode-enum) mode)** | void |  |
| **SetSPOServicePrioritizationAppRegistration(Guid appId, bool enabled, bool enabledHasValue, int quotaMultiplier, bool quotaMultiplierHasValue)** | void |  |
| **SetSPOStructuralNavigationCacheSiteState(string siteUrl, bool isEnabled)** | void |  |
| **SetSPOStructuralNavigationCacheWebState(string webUrl, bool isEnabled)** | void |  |
| **SetSPOSyntexApplicationsClearOverrideSharingCapability(Guid owningApplicationId)** | void |  |
| **SetSPOSyntexApplicationsSharingCapability(Guid owningApplicationId, [SharingCapabilities](#sharingcapabilities-enum) sharingCapability, bool overrideTenantSharingCapability)** | void |  |
| **SetTenantCdnEnabled([SPOTenantCdnType](#spotenantcdntype-enum) cdnType, bool isEnabled)** | void |  |
| **SetTenantCdnPolicy([SPOTenantCdnType](#spotenantcdntype-enum) cdnType, [SPOTenantCdnPolicyType](#spotenantcdnpolicytype-enum) policyType, string policyValue)** | void |  |
| **SetTenantIdentityMigrationState(TenantIdentityMigrationState state)** | void |  |
| **SetTenantOutOfBoxSiteTemplateSettings([TenantOutOfBoxSiteTemplateSettings](#tenantoutofboxsitetemplatesettings-class) updateInfo)** | ClientResult<[TenantOutOfBoxSiteTemplateSettings](#tenantoutofboxsitetemplatesettings-class)> |  |
| **SetUseGraphUrlAppsListSetting(string useGraphUrlAppsList)** | void |  |
| **SetUseGraphUrlIsEnabledSetting(bool useGraphUrlIsEnabled)** | void |  |
| **SetUseGraphUrlSettings(bool useGraphUrlIsEnabled, string useGraphUrlAppsList)** | void |  |
| **SetWebTheme(string themeName, string webUrl)** | ClientResult<string> |  |
| **SetWorkflows2013Enabled(bool enabled)** | void |  |
| **StartSPOCrossTenantContentMove(MnAWorkManagerContentType workManagerContentType, string sourceContentKey, string targetContentKey, string targetCrossTenantHostUrl, DateTime preferredMoveBeginDate, DateTime preferredMoveEndDate, bool validationOnly, bool force)** | ClientResult<string> |  |
| **StopSPOCrossTenantContentMove(MnAWorkManagerContentType workManagerContentType, string moveJobKey)** | ClientResult<string> |  |
| **SwapSite(string sourceUrl, string targetUrl, string archiveUrl)** | [SpoOperation](#spooperation-class) |  |
| **SwapSiteWithSmartGestureOption(string sourceUrl, string targetUrl, string archiveUrl, bool includeSmartGestures)** | [SpoOperation](#spooperation-class) |  |
| **SwapSiteWithSmartGestureOptionForce(string sourceUrl, string targetUrl, string archiveUrl, bool includeSmartGestures, bool force)** | [SpoOperation](#spooperation-class) |  |
| **SwitchFileRequestBrandingProfiles()** | void |  |
| **SyncAadB2BManagementPolicy()** | void |  |
| **SyncVersionPolicyForLibrary(string siteUrl, [SPOListParameters](#spolistparameters-class) listParams, string[] fileTypes, bool excludeDefaultPolicy)** | [SpoOperation](#spooperation-class) |  |
| **UnarchiveOdbById(Guid siteId, DateTime keepUnarchivedUntil)** | void |  |
| **UnarchiveSiteById(Guid siteId)** | [SpoOperation](#spooperation-class) |  |
| **UnarchiveSiteByUrl(string siteUrl)** | [SpoOperation](#spooperation-class) |  |
| **UnlockSensitivityLabelEncryptedFile(string fileUrl, string justificationText)** | void |  |
| **UnregisterHubSite(string siteUrl)** | void |  |
| **UnregisterHubSiteById(Guid hubSiteId)** | void |  |
| **Update()** | void |  |
| **UpdatePortalLaunchWaves(string siteUrl, string status, bool walkBack)** | [SPOPortalLaunchValidationResult](#spoportallaunchvalidationresult-class) |  |
| **UpdateSiteDesign([TenantSiteDesign](#tenantsitedesign-class) updateInfo)** | [TenantSiteDesign](#tenantsitedesign-class) |  |
| **UpdateSiteScript([TenantSiteScript](#tenantsitescript-class) updateInfo)** | [TenantSiteScript](#tenantsitescript-class) |  |
| **UpdateSiteScriptPackage([TenantSiteScript](#tenantsitescript-class) updateInfo)** | [TenantSiteScript](#tenantsitescript-class) |  |
| **UpdateTargetedSite(string siteUrl, HomeSiteConfigurationParam configurationParam)** | ClientResult<TargetedSiteDetails> |  |
| **UpdateTenantTheme(string name, string themeJson)** | ClientResult<bool> |  |
| **UpdateTenantThemeAdvanced(string name, string themeJson, bool shouldParseColorPair)** | ClientResult<bool> |  |
| **UpdateUnlicensedOdbActiveStorageDateById(Guid siteId, DateTime keepUnarchivedUntil)** | void |  |
| **UpdateUserTypeFromAzureAD(string siteUrl, string loginName)** | User |  |
| **UpdateUserTypeFromAzureADForAllSites(string loginName)** | [SPOSitePropertiesEnumerable](#spositepropertiesenumerable-class) |  |
| **UpdateUserTypesFromAzureADForSite(string siteUrl)** | ClientObjectList<User> |  |
| **UploadCustomFontsAndCatalog(IList<CustomFontsResource> customFontFiles, string libUrl)** | ClientResult<bool> |  |
| **ValidateHomeSite(ValidationActionType validationActionType, string siteUrl)** | void |  |
| **ValidateMultipleHomeSitesParameterExists(bool hasParameters)** | void |  |
| **ValidateVivaHomeGAParametersExists(bool hasParameters)** | void |  |
| **ValidateVivaHomeParameterExists(bool hasParameters)** | void |  |
| **VerifySPOTenantOrgRelation(OrgRelationScenario scenario, OrgRelationRole partnerRole, string partnerMySiteHostUrl)** | ClientResult<OrgRelationVerificationStatus> |  |
## TenantBrowseUserInfoPolicyValue Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **ApplyToNoUsers** |  |
| **ApplyToGuestAndExternalUsers** |  |
| **ApplyToInternalUsers** |  |
| **ApplyToAllUsers** |  |
## TenantFontPackage Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ID** | Guid |  |
| **IsHidden** | bool |  |
| **IsValid** | bool |  |
| **PackageJson** | string |  |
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
| **TenantFontPackage(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## TenantFontPackageCreationParameters Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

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
## TenantFontPackagePropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **ID** | string |  |
| **IsHidden** | string |  |
| **IsValid** | string |  |
| **PackageJson** | string |  |
| **Title** | string |  |
## TenantListDesign Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Description** | string |  |
| **DesignType** | [TenantTemplateDesignType](#tenanttemplatedesigntype-enum) |  |
| **Id** | Guid |  |
| **ListColor** | [TenantListDesignColor](#tenantlistdesigncolor-enum) |  |
| **ListIcon** | [TenantListDesignIcon](#tenantlistdesignicon-enum) |  |
| **SiteScriptIds** | Guid[] |  |
| **TargetPlatforms** | string[] |  |
| **TemplateFeatures** | string[] |  |
| **ThumbnailUrl** | string |  |
| **Title** | string |  |
| **Version** | int |  |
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
| **TenantListDesign(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## TenantListDesignColor Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **DarkRed** |  |
| **Red** |  |
| **Orange** |  |
| **Green** |  |
| **DarkGreen** |  |
| **Teal** |  |
| **Blue** |  |
| **NavyBlue** |  |
| **BluePurple** |  |
| **DarkBlue** |  |
| **Lavendar** |  |
| **Pink** |  |
## TenantListDesignCreationInfo Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Description** | string |  |
| **ListColor** | [TenantListDesignColor](#tenantlistdesigncolor-enum) |  |
| **ListIcon** | [TenantListDesignIcon](#tenantlistdesignicon-enum) |  |
| **SiteScriptIds** | Guid[] |  |
| **TemplateFeatures** | string[] |  |
| **ThumbnailUrl** | string |  |
| **Title** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TenantListDesignIcon Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **Bug** |  |
| **Calendar** |  |
| **BullseyeTarget** |  |
| **ClipboardList** |  |
| **Airplane** |  |
| **Rocket** |  |
| **Color** |  |
| **Insights** |  |
| **CubeShape** |  |
| **TestBeakerSolid** |  |
| **Robot** |  |
| **Savings** |  |
## TenantListDesignPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **Description** | string |  |
| **DesignType** | string |  |
| **Id** | string |  |
| **ListColor** | string |  |
| **ListIcon** | string |  |
| **SiteScriptIds** | string |  |
| **TargetPlatforms** | string |  |
| **TemplateFeatures** | string |  |
| **ThumbnailUrl** | string |  |
| **Title** | string |  |
| **Version** | string |  |
## TenantLog Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **LastAvailableTimeInUtc** | DateTime |  |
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
| **TenantLog(ClientRuntimeContext context)** |  |
| **TenantLog(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetEntries(DateTime beginDateTimeUtc, DateTime endDateTimeUtc, uint nRows)** | ClientObjectList<[TenantLogEntry](#tenantlogentry-class)> |  |
| **GetEntriesByCorrelationId(DateTime beginDateTimeUtc, DateTime endDateTimeUtc, uint nRows, Guid correlationId)** | ClientObjectList<[TenantLogEntry](#tenantlogentry-class)> |  |
| **GetEntriesBySource(DateTime beginDateTimeUtc, DateTime endDateTimeUtc, uint nRows, int source)** | ClientObjectList<[TenantLogEntry](#tenantlogentry-class)> |  |
| **GetEntriesByUser(DateTime beginDateTimeUtc, DateTime endDateTimeUtc, uint nRows, string user)** | ClientObjectList<[TenantLogEntry](#tenantlogentry-class)> |  |
## TenantLogEntry Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **CategoryId** | int |  |
| **CorrelationId** | Guid |  |
| **Message** | string |  |
| **Source** | int |  |
| **TimestampUtc** | DateTime |  |
| **User** | string |  |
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
| **TenantLogEntry(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## TenantLogEntryPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **CategoryId** | string |  |
| **CorrelationId** | string |  |
| **Message** | string |  |
| **Source** | string |  |
| **TimestampUtc** | string |  |
| **User** | string |  |
## TenantLogPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **LastAvailableTimeInUtc** | string |  |
## TenantObjectPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **TenantDataLossPreventionQuarantineSettings** | string |  |
## TenantOutOfBoxSiteTemplateSettings Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Id** | Guid |  |
| **IsHidden** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TenantPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **AddressbarLinkPermission** | string |  |
| **AIBuilderDefaultPowerAppsEnvironment** | string |  |
| **AIBuilderEnabled** | string |  |
| **AIBuilderEnabledInContentCenter** | string |  |
| **AIBuilderSiteInfoList** | string |  |
| **AIBuilderSiteList** | string |  |
| **AIBuilderSiteListFileName** | string |  |
| **AllOrganizationSecurityGroupId** | string |  |
| **AllowAnonymousMeetingParticipantsToAccessWhiteboards** | string |  |
| **AllowAppsBypassOfUnmanagedDevicePolicy** | string |  |
| **AllowClassicPublishingSiteCreation** | string |  |
| **AllowCommentsTextOnEmailEnabled** | string |  |
| **AllowDownloadingNonWebViewableFiles** | string |  |
| **AllowedDomainListForSyncClient** | string |  |
| **AllowEditing** | string |  |
| **AllowEveryoneExceptExternalUsersClaimInPrivateSite** | string |  |
| **AllowFileArchive** | string |  |
| **AllowFileArchiveOnNewSitesByDefault** | string |  |
| **AllowGuestUserShareToUsersNotInSiteCollection** | string |  |
| **AllowLegacyAuthProtocolsEnabledSetting** | string |  |
| **AllowLegacyBrowserAuthProtocolsEnabledSetting** | string |  |
| **AllowLimitedAccessOnUnmanagedDevices** | string |  |
| **AllowOverrideForBlockUserInfoVisibility** | string |  |
| **AllowSelectSecurityGroupsInSPSitesList** | string |  |
| **AllowSelectSGsInODBListInTenant** | string |  |
| **AllowSensitivityLabelOnRecords** | string |  |
| **AllowSharingOutsideRestrictedAccessControlGroups** | string |  |
| **AllowWebPropertyBagUpdateWhenDenyAddAndCustomizePagesIsEnabled** | string |  |
| **AmplifyAdminSettings** | string |  |
| **AnyoneLinkTrackUsers** | string |  |
| **AppAccessInformationBarriersAllowList** | string |  |
| **AppBypassInformationBarriers** | string |  |
| **ApplyAppEnforcedRestrictionsToAdHocRecipients** | string |  |
| **AppOnlyBypassPeoplePickerPolicies** | string |  |
| **ArchivedFileStorageUsageMB** | string |  |
| **ArchiveRedirectUrl** | string |  |
| **AuthContextResilienceMode** | string |  |
| **AutofillColumnsCustomModelEnabled** | string |  |
| **AutofillColumnsCustomModelSettings** | string |  |
| **AutofillColumnsEnabled** | string |  |
| **AutofillColumnsSiteInfoList** | string |  |
| **AutofillColumnsSiteList** | string |  |
| **AutofillColumnsSiteListFileName** | string |  |
| **BaselineSecurityModeThirdPartyAppHPA** | string |  |
| **BccExternalSharingInvitations** | string |  |
| **BccExternalSharingInvitationsList** | string |  |
| **BlockAccessOnUnmanagedDevices** | string |  |
| **BlockAppAccessWithAuthenticationContext** | string |  |
| **BlockDownloadFileTypeIds** | string |  |
| **BlockDownloadFileTypePolicy** | string |  |
| **BlockDownloadLinksFileType** | string |  |
| **BlockDownloadOfAllFilesForGuests** | string |  |
| **BlockDownloadOfAllFilesOnUnmanagedDevices** | string |  |
| **BlockDownloadOfViewableFilesForGuests** | string |  |
| **BlockDownloadOfViewableFilesOnUnmanagedDevices** | string |  |
| **BlockMacSync** | string |  |
| **BlockSendLabelMismatchEmail** | string |  |
| **BlockUserInfoVisibility** | string |  |
| **BlockUserInfoVisibilityInOneDrive** | string |  |
| **BlockUserInfoVisibilityInSharePoint** | string |  |
| **BonusStorageQuotaMB** | string |  |
| **BusinessConnectivityServiceDisabled** | string |  |
| **ClassicPagesRestrictMode** | string |  |
| **CommentsOnFilesDisabled** | string |  |
| **CommentsOnListItemsDisabled** | string |  |
| **CommentsOnSitePagesDisabled** | string |  |
| **CompatibilityRange** | string |  |
| **ConditionalAccessPolicy** | string |  |
| **ConditionalAccessPolicyErrorHelpLink** | string |  |
| **ContentSecurityPolicyConfigSynced** | string |  |
| **ContentSecurityPolicyEnforcement** | string |  |
| **ContentTypeSyncSiteTemplatesList** | string |  |
| **CopilotSearchOptIn** | string |  |
| **CoreAnyoneSharingLinkMaxExpirationInDays** | string |  |
| **CoreAnyoneSharingLinkRecommendedExpirationInDays** | string |  |
| **CoreBlockGuestsAsSiteAdmin** | string |  |
| **CoreDefaultLinkToExistingAccess** | string |  |
| **CoreDefaultShareLinkRole** | string |  |
| **CoreDefaultShareLinkScope** | string |  |
| **CoreLoopDefaultSharingLinkRole** | string |  |
| **CoreLoopDefaultSharingLinkScope** | string |  |
| **CoreLoopSharingCapability** | string |  |
| **CoreOrganizationSharingLinkMaxExpirationInDays** | string |  |
| **CoreOrganizationSharingLinkRecommendedExpirationInDays** | string |  |
| **CoreRequestFilesLinkEnabled** | string |  |
| **CoreRequestFilesLinkExpirationInDays** | string |  |
| **CoreSharingCapability** | string |  |
| **CustomizedExternalSharingServiceUrl** | string |  |
| **CustomScriptsRestrictMode** | string |  |
| **DataverseUsageConsentEnabled** | string |  |
| **DefaultContentCenterSite** | string |  |
| **DefaultLanguageForSiteCreation** | string |  |
| **DefaultLinkPermission** | string |  |
| **DefaultODBMode** | string |  |
| **DefaultSharingLinkType** | string |  |
| **DelayContentSecurityPolicyEnforcement** | string |  |
| **DelayDenyAddAndCustomizePagesEnforcement** | string |  |
| **DelayDenyAddAndCustomizePagesEnforcementOnClassicPublishingSites** | string |  |
| **DelegateRestrictedAccessControlConfiguration** | string |  |
| **DelegateRestrictedContentDiscoveryConfiguration** | string |  |
| **DenySelectSecurityGroupsInSPSitesList** | string |  |
| **DenySelectSGsInODBListInTenant** | string |  |
| **DisableAddToOneDrive** | string |  |
| **DisableBackToClassic** | string |  |
| **DisableCustomAppAuthentication** | string |  |
| **DisabledAdaptiveCardExtensionIds** | string |  |
| **DisabledModernListTemplateIds** | string |  |
| **DisableDocumentLibraryDefaultLabeling** | string |  |
| **DisabledWebPartIds** | string |  |
| **DisableOutlookPSTVersionTrimming** | string |  |
| **DisablePersonalListCreation** | string |  |
| **DisableReportProblemDialog** | string |  |
| **DisableSharePointStoreAccess** | string |  |
| **DisableSpacesActivation** | string |  |
| **DisableSpfxTopBottomPlaceholdersInElevatedContent** | string |  |
| **DisableTeamsMeetingRecordingDeletedNotification** | string |  |
| **DisableVivaConnectionsAnalytics** | string |  |
| **DisallowInfectedFileDownload** | string |  |
| **DisplayNamesOfFileViewers** | string |  |
| **DisplayNamesOfFileViewersInSpo** | string |  |
| **DisplayStartASiteOption** | string |  |
| **DocumentUnderstandingEnabled** | string |  |
| **DocumentUnderstandingEnabledInContentCenter** | string |  |
| **DocumentUnderstandingSiteInfoList** | string |  |
| **DocumentUnderstandingSiteList** | string |  |
| **DocumentUnderstandingSiteListFileName** | string |  |
| **EmailAttestationEnabled** | string |  |
| **EmailAttestationReAuthDays** | string |  |
| **EmailAttestationRequired** | string |  |
| **EnableAgentWorkerSharingDisclaimer** | string |  |
| **EnableAIPIntegration** | string |  |
| **EnableAutoExpirationVersionTrim** | string |  |
| **EnableAutoNewsDigest** | string |  |
| **EnableAzureADB2BIntegration** | string |  |
| **EnabledFlightAllowAADB2BSkipCheckingOTP** | string |  |
| **EnableDirectToCustomerBilling** | string |  |
| **EnableDiscoverableByOrganizationForVideos** | string |  |
| **EnableGuestSignInAcceleration** | string |  |
| **EnableMediaReactions** | string |  |
| **EnableMinimumVersionRequirement** | string |  |
| **EnableMipSiteLabel** | string |  |
| **EnableNotificationsSubscriptions** | string |  |
| **EnablePromotedFileHandlers** | string |  |
| **EnableRestrictedAccessControl** | string |  |
| **EnableSensitivityLabelForOneNote** | string |  |
| **EnableSensitivityLabelForPDF** | string |  |
| **EnableSensitivityLabelForVideoFiles** | string |  |
| **EnableSiteArchive** | string |  |
| **EnableTenantRestrictionsInsights** | string |  |
| **EnforceRequestDigest** | string |  |
| **ESignatureAppList** | string |  |
| **ESignatureEnabled** | string |  |
| **ESignatureSiteInfoList** | string |  |
| **ESignatureSiteList** | string |  |
| **ESignatureSiteListFileName** | string |  |
| **ESignatureThirdPartyProviderInfoList** | string |  |
| **ESignatureThirdPartyProviderList** | string |  |
| **ESignatureThirdPartyProviderListFileName** | string |  |
| **ExcludedBlockDownloadGroupIds** | string |  |
| **ExcludedFileExtensionsForSyncClient** | string |  |
| **ExemptNativeUsersFromTenantLevelRestricedAccessControl** | string |  |
| **ExpireVersionsAfterDays** | string |  |
| **ExtendPermissionsToUnprotectedFiles** | string |  |
| **ExternalServicesEnabled** | string |  |
| **ExternalUserExpirationRequired** | string |  |
| **ExternalUserExpireInDays** | string |  |
| **FileAnonymousLinkType** | string |  |
| **FilePickerExternalImageSearchEnabled** | string |  |
| **FilePreviewAllowedDomainList** | string |  |
| **FileVersionPolicyXml** | string |  |
| **FolderAnonymousLinkType** | string |  |
| **GuestSharingGroupAllowListInTenant** | string |  |
| **GuestSharingGroupAllowListInTenantByGroupId** | string |  |
| **GuestSharingGroupAllowListInTenantByPrincipalIdentity** | string |  |
| **HardDeprecationRPSEnabled** | string |  |
| **HasAdminCompletedCUConfiguration** | string |  |
| **HasIntelligentContentServicesCapability** | string |  |
| **HasTopicExperiencesCapability** | string |  |
| **HideDefaultThemes** | string |  |
| **HideSyncButtonOnDocLib** | string |  |
| **HideSyncButtonOnODB** | string |  |
| **IBImplicitGroupBased** | string |  |
| **ImageTaggingOption** | string |  |
| **ImageTaggingSiteInfoList** | string |  |
| **ImageTaggingSiteList** | string |  |
| **ImageTaggingSiteListFileName** | string |  |
| **IncludeAtAGlanceInShareEmails** | string |  |
| **InformationBarriersSuspension** | string |  |
| **IPAddressAllowList** | string |  |
| **IPAddressEnforcement** | string |  |
| **IPAddressWACTokenLifetime** | string |  |
| **IsAppBarTemporarilyDisabled** | string |  |
| **IsCollabMeetingNotesFluidEnabled** | string |  |
| **IsDataAccessInCardDesignerEnabled** | string |  |
| **IsEnableAppAuthPopUpEnabled** | string |  |
| **IsFilePreviewDomainRestrictionEnabled** | string |  |
| **IsFluidEnabled** | string |  |
| **IsHubSitesMultiGeoFlightEnabled** | string |  |
| **IsLoopEnabled** | string |  |
| **IsMnAFlightEnabled** | string |  |
| **IsMultiGeo** | string |  |
| **IsMultipleHomeSitesFlightEnabled** | string |  |
| **IsMultipleVivaConnectionsFlightEnabled** | string |  |
| **IsOnlyCertifiedAppsAllowed** | string |  |
| **IsSelfServiceContainerTypeManagementEnabled** | string |  |
| **IsTenantAdminReadOnlyAdvanceNoticeEnabled** | string |  |
| **IsUnmanagedSyncClientForTenantRestricted** | string |  |
| **IsUnmanagedSyncClientRestrictionFlightEnabled** | string |  |
| **IsVivaHomeFlightEnabled** | string |  |
| **IsVivaHomeGAFlightEnabled** | string |  |
| **IsWBFluidEnabled** | string |  |
| **KnowledgeAgentEnabled** | string |  |
| **KnowledgeAgentScopeMode** | string |  |
| **KnowledgeAgentSiteInfoList** | string |  |
| **KnowledgeAgentSiteList** | string |  |
| **KnowledgeAgentSiteListFileName** | string |  |
| **LabelMismatchEmailHelpLink** | string |  |
| **LegacyAuthProtocolsEnabled** | string |  |
| **LegacyBrowserAuthProtocolsEnabled** | string |  |
| **LimitedAccessFileType** | string |  |
| **M365AdditionalStorageSPOEnabled** | string |  |
| **M365SharePointStorageEnabled** | string |  |
| **MachineLearningCaptureEnabled** | string |  |
| **MajorVersionLimit** | string |  |
| **MarkAllFilesAsSensitiveByDefault** | string |  |
| **MarkNewFilesSensitiveByDefault** | string |  |
| **MassDeleteNotificationDisabled** | string |  |
| **MassDeleteNotificationDisabledForODB** | string |  |
| **MassDeleteNotificationDisabledForSPO** | string |  |
| **MaxSiteStorageQuotaMB** | string |  |
| **MediaTranscription** | string |  |
| **MediaTranscriptionAutomaticFeatures** | string |  |
| **MobileFriendlyUrlEnabledInTenant** | string |  |
| **NewSharePointExperienceOptIn** | string |  |
| **NoAccessRedirectUrl** | string |  |
| **NotificationsInOneDriveForBusinessEnabled** | string |  |
| **NotificationsInSharePointEnabled** | string |  |
| **NotifyOwnersWhenInvitationsAccepted** | string |  |
| **NotifyOwnersWhenItemsReshared** | string |  |
| **OCRAdminODBGroupList** | string |  |
| **OCRAdminODBUserList** | string |  |
| **OCRAdminSiteInfoList** | string |  |
| **OCRAdminSiteList** | string |  |
| **OCRAdminSiteListFileName** | string |  |
| **OCRComplianceODBGroupList** | string |  |
| **OCRComplianceODBUserList** | string |  |
| **OCRComplianceSiteInfoList** | string |  |
| **OCRComplianceSiteList** | string |  |
| **OCRComplianceSiteListFileName** | string |  |
| **OCRModeForAdminODBs** | string |  |
| **OCRModeForAdminSites** | string |  |
| **OCRModeForComplianceODBs** | string |  |
| **OCRModeForComplianceSites** | string |  |
| **ODBAccessRequests** | string |  |
| **ODBMembersCanShare** | string |  |
| **ODBSensitivityRefreshWindowInHours** | string |  |
| **ODBSharingCapability** | string |  |
| **ODBTranslationEnabled** | string |  |
| **OfficeClientADALDisabled** | string |  |
| **OneDriveAnyoneSharingLinkMaxExpirationInDays** | string |  |
| **OneDriveAnyoneSharingLinkRecommendedExpirationInDays** | string |  |
| **OneDriveBlockGuestsAsSiteAdmin** | string |  |
| **OneDriveDefaultLinkToExistingAccess** | string |  |
| **OneDriveDefaultShareLinkRole** | string |  |
| **OneDriveDefaultShareLinkScope** | string |  |
| **OneDriveForGuestsEnabled** | string |  |
| **OneDriveLoopDefaultSharingLinkRole** | string |  |
| **OneDriveLoopDefaultSharingLinkScope** | string |  |
| **OneDriveLoopSharingCapability** | string |  |
| **OneDriveOrganizationSharingLinkMaxExpirationInDays** | string |  |
| **OneDriveOrganizationSharingLinkRecommendedExpirationInDays** | string |  |
| **OneDriveRequestFilesLinkEnabled** | string |  |
| **OneDriveRequestFilesLinkExpirationInDays** | string |  |
| **OneDriveStorageQuota** | string |  |
| **OptOutOfGrooveBlock** | string |  |
| **OptOutOfGrooveSoftBlock** | string |  |
| **OrgNewsSiteUrl** | string |  |
| **OrphanedPersonalSitesRetentionPeriod** | string |  |
| **OwnerAnonymousNotification** | string |  |
| **PermissiveBrowserFileHandlingOverride** | string |  |
| **PrebuiltEnabled** | string |  |
| **PrebuiltEnabledInContentCenter** | string |  |
| **PrebuiltSiteInfoList** | string |  |
| **PrebuiltSiteList** | string |  |
| **PrebuiltSiteListFileName** | string |  |
| **PreventExternalUsersFromResharing** | string |  |
| **ProvisionSharedWithEveryoneFolder** | string |  |
| **PublicCdnAllowedFileTypes** | string |  |
| **PublicCdnEnabled** | string |  |
| **PublicCdnOrigins** | string |  |
| **RecycleBinRetentionPeriod** | string |  |
| **ReduceTempTokenLifetimeEnabled** | string |  |
| **ReduceTempTokenLifetimeValue** | string |  |
| **RequireAcceptingAccountMatchInvitedAccount** | string |  |
| **RequireAnonymousLinksExpireInDays** | string |  |
| **ResourceQuota** | string |  |
| **ResourceQuotaAllocated** | string |  |
| **RestrictedAccessControlForOneDriveErrorHelpLink** | string |  |
| **RestrictedAccessControlforSitesErrorHelpLink** | string |  |
| **RestrictedOneDriveLicense** | string |  |
| **RestrictedSharePointLicense** | string |  |
| **RestrictExternalSharing** | string |  |
| **RestrictExternalSharingForAgents** | string |  |
| **RestrictResourceAccountAccess** | string |  |
| **RootSiteUrl** | string |  |
| **SearchResolveExactEmailOrUPN** | string |  |
| **SelfServiceSiteCreationDisabled** | string |  |
| **SharePointAddInsBlocked** | string |  |
| **SharePointAddInsDisabled** | string |  |
| **SharingAllowedDomainList** | string |  |
| **SharingBlockedDomainList** | string |  |
| **SharingCapability** | string |  |
| **SharingDomainRestrictionMode** | string |  |
| **ShowAllUsersClaim** | string |  |
| **ShowEveryoneClaim** | string |  |
| **ShowEveryoneExceptExternalUsersClaim** | string |  |
| **ShowNGSCDialogForSyncOnODB** | string |  |
| **ShowOpenInDesktopOptionForSyncedFiles** | string |  |
| **ShowPeoplePickerGroupSuggestionsForIB** | string |  |
| **ShowPeoplePickerSuggestionsForGuestUsers** | string |  |
| **SignInAccelerationDomain** | string |  |
| **SiteOwnerManageLegacyServicePrincipalEnabled** | string |  |
| **SiteOwnersCanAccessMissingContent** | string |  |
| **SmartWikiEntryScope** | string |  |
| **SmartWikiEntrySiteInfoList** | string |  |
| **SmartWikiEntrySiteList** | string |  |
| **SocialBarOnSitePagesDisabled** | string |  |
| **SpecialCharactersStateInFileFolderNames** | string |  |
| **SPJitDlpPolicyData** | string |  |
| **StartASiteFormUrl** | string |  |
| **StopAlerts** | string |  |
| **StopNew2010Workflows** | string |  |
| **StopNew2013Workflows** | string |  |
| **StorageQuota** | string |  |
| **StorageQuotaAllocated** | string |  |
| **StreamLaunchConfig** | string |  |
| **StreamLaunchConfigLastUpdated** | string |  |
| **StreamLaunchConfigUpdateCount** | string |  |
| **SyncPrivacyProfileProperties** | string |  |
| **SyntexBillingSubscriptionSettings** | string |  |
| **SyntexInternalFeatureFlags** | string |  |
| **SyntexMediaAnalyticsSettings** | string |  |
| **SyntexPaygFeatureActivations** | string |  |
| **SyntexPlaybackTranscriptTranslationSettings** | string |  |
| **SyntexPowerAppsEnvironmentsContext** | string |  |
| **TaxonomyTaggingEnabled** | string |  |
| **TaxonomyTaggingSiteInfoList** | string |  |
| **TaxonomyTaggingSiteList** | string |  |
| **TaxonomyTaggingSiteListFileName** | string |  |
| **TlsTokenBindingPolicyValue** | string |  |
| **TranslationEnabled** | string |  |
| **TranslationSiteInfoList** | string |  |
| **TranslationSiteList** | string |  |
| **TranslationSiteListFileName** | string |  |
| **UniversalAnnotationDisabled** | string |  |
| **UnlicensedOdbActiveStorageRetentionPeriod** | string |  |
| **UnlicensedOdbSyntexBillingEnabled** | string |  |
| **UseFindPeopleInPeoplePicker** | string |  |
| **UsePersistentCookiesForExplorerView** | string |  |
| **VersionPolicyFileTypeOverride** | string |  |
| **ViewersCanCommentOnMediaDisabled** | string |  |
| **ViewInFileExplorerEnabled** | string |  |
| **WhoCanShareAllowListInTenant** | string |  |
| **WhoCanShareAllowListInTenantByGroupId** | string |  |
| **WhoCanShareAllowListInTenantByPrincipalIdentity** | string |  |
| **Workflow2010Disabled** | string |  |
| **Workflows2013State** | string |  |
## TenantSiteDesign Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Description** | string |  |
| **DesignPackageId** | Guid |  |
| **DesignType** | [TenantTemplateDesignType](#tenanttemplatedesigntype-enum) |  |
| **Id** | Guid |  |
| **IsDefault** | bool |  |
| **PreviewImageAltText** | string |  |
| **PreviewImageUrl** | string |  |
| **SiteScriptIds** | Guid[] |  |
| **ThumbnailUrl** | string |  |
| **Title** | string |  |
| **Version** | int |  |
| **WebTemplate** | string |  |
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
| **TenantSiteDesign(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## TenantSiteDesignCreationInfo Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Description** | string |  |
| **DesignPackageId** | Guid |  |
| **IsDefault** | bool |  |
| **PreviewImageAltText** | string |  |
| **PreviewImageUrl** | string |  |
| **SiteScriptIds** | Guid[] |  |
| **ThumbnailUrl** | string |  |
| **Title** | string |  |
| **WebTemplate** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TenantSiteDesignPrincipal Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **DisplayName** | string |  |
| **PrincipalName** | string |  |
| **Rights** | [TenantSiteDesignPrincipalRights](#tenantsitedesignprincipalrights-enum) |  |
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
| **TenantSiteDesignPrincipal(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## TenantSiteDesignPrincipalPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **DisplayName** | string |  |
| **PrincipalName** | string |  |
| **Rights** | string |  |
## TenantSiteDesignPrincipalRights Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **View** |  |
## TenantSiteDesignPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **Description** | string |  |
| **DesignPackageId** | string |  |
| **DesignType** | string |  |
| **Id** | string |  |
| **IsDefault** | string |  |
| **PreviewImageAltText** | string |  |
| **PreviewImageUrl** | string |  |
| **SiteScriptIds** | string |  |
| **ThumbnailUrl** | string |  |
| **Title** | string |  |
| **Version** | string |  |
| **WebTemplate** | string |  |
## TenantSiteDesignRun Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Id** | Guid |  |
| **SiteDesignId** | Guid |  |
| **SiteDesignTitle** | string |  |
| **SiteDesignVersion** | int |  |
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
| **TenantSiteDesignRun(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## TenantSiteDesignRunPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **Id** | string |  |
| **SiteDesignId** | string |  |
| **SiteDesignTitle** | string |  |
| **SiteDesignVersion** | string |  |
| **SiteId** | string |  |
| **WebId** | string |  |
## TenantSiteDesignTask Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Id** | Guid |  |
| **LogonName** | string |  |
| **SiteDesignId** | Guid |  |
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
| **TenantSiteDesignTask(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## TenantSiteDesignTaskPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **Id** | string |  |
| **LogonName** | string |  |
| **SiteDesignId** | string |  |
| **SiteId** | string |  |
| **WebId** | string |  |
## TenantSiteScript Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Content** | string |  |
| **ContentStream** | Stream |  |
| **Description** | string |  |
| **Id** | Guid |  |
| **IsSiteScriptPackage** | bool |  |
| **Title** | string |  |
| **Version** | int |  |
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
| **TenantSiteScript(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## TenantSiteScriptActionOutcome Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **Success** |  |
| **Failure** |  |
| **NoOp** |  |
| **SucceededWithException** |  |
## TenantSiteScriptActionResult Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Outcome** | [TenantSiteScriptActionOutcome](#tenantsitescriptactionoutcome-enum) |  |
| **OutcomeText** | string |  |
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
| **TenantSiteScriptActionResult(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## TenantSiteScriptActionResultPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **Outcome** | string |  |
| **OutcomeText** | string |  |
| **Title** | string |  |
## TenantSiteScriptActionStatus Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ActionIndex** | int |  |
| **ActionKey** | Guid |  |
| **ActionTitle** | string |  |
| **OrdinalIndex** | int |  |
| **OutcomeCode** | [TenantSiteScriptActionOutcome](#tenantsitescriptactionoutcome-enum) |  |
| **OutcomeText** | string |  |
| **SiteScriptID** | Guid |  |
| **SiteScriptIndex** | int |  |
| **SiteScriptTitle** | string |  |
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
| **TenantSiteScriptActionStatus(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## TenantSiteScriptActionStatusPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **ActionIndex** | string |  |
| **ActionKey** | string |  |
| **ActionTitle** | string |  |
| **OrdinalIndex** | string |  |
| **OutcomeCode** | string |  |
| **OutcomeText** | string |  |
| **SiteScriptID** | string |  |
| **SiteScriptIndex** | string |  |
| **SiteScriptTitle** | string |  |
## TenantSiteScriptCreationInfo Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Content** | string |  |
| **ContentStream** | Stream |  |
| **Description** | string |  |
| **Title** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TenantSiteScriptPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **Content** | string |  |
| **ContentStream** | string |  |
| **Description** | string |  |
| **Id** | string |  |
| **IsSiteScriptPackage** | string |  |
| **Title** | string |  |
| **Version** | string |  |
## TenantSiteScriptSerializationInfo Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **IncludeBranding** | bool |  |
| **IncludedLists** | string[] |  |
| **IncludedPages** | string[] |  |
| **IncludeLinksToExportedItems** | bool |  |
| **IncludeRegionalSettings** | bool |  |
| **IncludeSiteExternalSharingCapability** | bool |  |
| **IncludeTheme** | bool |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TenantSiteScriptSerializationResult Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **JSON** | string |  |
| **PackageStream** | Stream |  |
| **Warnings** | string[] |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## TenantTemplateDesignType Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **Site** |  |
| **List** |  |
## UpdateGroupSitePropertiesParameters Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **storageMaximumLevel** | long |  |
| **storageWarningLevel** | long |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## UserInfo Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **email** | string |  |
| **loginName** | string |  |
| **name** | string |  |
| **userPrincipalName** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## UserMigrationProperties Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **OdbMigrationStatus** | [OdbMigrationStatus](#odbmigrationstatus-enum) |  |
| **SourcePuid** | string |  |
| **SourceUpn** | string |  |
| **TargetPuid** | string |  |
| **TargetUpn** | string |  |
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
| **UserMigrationProperties(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## UserMigrationPropertiesEnumerable Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientObjectCollection<[UserMigrationProperties](#usermigrationproperties-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **NextStartToken** | string |  |
| **Item** | [UserMigrationProperties](#usermigrationproperties-class) |  |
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
| **UserMigrationPropertiesEnumerable(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## UserMigrationPropertiesEnumerableFilter Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration

Base class: ClientValueObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **BatchId** | string |  |
| **StartToken** | string |  |
| **TypeId** | string |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **WriteToXml(XmlWriter writer, SerializationContext serializationContext)** | void |  |
## UserMigrationPropertiesEnumerablePropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **NextStartToken** | string |  |
## UserMigrationPropertiesPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Fields

| Name | Type | Summary |
|---|---|---|
| **OdbMigrationStatus** | string |  |
| **SourcePuid** | string |  |
| **SourceUpn** | string |  |
| **TargetPuid** | string |  |
| **TargetUpn** | string |  |
## WorkloadEnum Enum

Namespace: Microsoft.Online.SharePoint.TenantAdministration



### Values

| Name | Summary |
|---|---|
| **SharePoint** |  |
| **OneDriveForBusiness** |  |
## SPO3rdPartyAADPermissionGrant Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration.Internal

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ClientId** | string |  |
| **ConsentType** | string |  |
| **IsDomainIsolated** | bool |  |
| **ObjectId** | string |  |
| **PackageName** | string |  |
| **Resource** | string |  |
| **Scope** | string |  |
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
| **SPO3rdPartyAADPermissionGrant(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SPO3rdPartyAADPermissionGrantManager Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration.Internal

Base class: ClientObjectCollection<[SPO3rdPartyAADPermissionGrant](#spo3rdpartyaadpermissiongrant-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [SPO3rdPartyAADPermissionGrant](#spo3rdpartyaadpermissiongrant-class) |  |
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
| **SPO3rdPartyAADPermissionGrantManager(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Add(string servicePrincipalId, string resource, string scope)** | void |  |
| **Remove(string servicePrincipalId, string resource, string scope)** | void |  |
## SPO3rdPartyAADPermissionGrantPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration.Internal



### Fields

| Name | Type | Summary |
|---|---|---|
| **ClientId** | string |  |
| **ConsentType** | string |  |
| **IsDomainIsolated** | string |  |
| **ObjectId** | string |  |
| **PackageName** | string |  |
| **Resource** | string |  |
| **Scope** | string |  |
## SPOWebAppServicePrincipal Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration.Internal

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AccountEnabled** | bool |  |
| **AppHelperId** | string |  |
| **AppId** | string |  |
| **AppsToDelete** | IList<string> |  |
| **GrantManager** | [SPO3rdPartyAADPermissionGrantManager](#spo3rdpartyaadpermissiongrantmanager-class) |  |
| **PermissionGrants** | [SPOWebAppServicePrincipalPermissionGrantCollection](#spowebappserviceprincipalpermissiongrantcollection-class) |  |
| **PermissionRequests** | [SPOWebAppServicePrincipalPermissionRequestCollection](#spowebappserviceprincipalpermissionrequestcollection-class) |  |
| **ReplyUrls** | IEnumerable<string> |  |
| **ServicePrincipalObjectIds** | IList<Guid> |  |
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
| **SPOWebAppServicePrincipal(ClientRuntimeContext context)** |  |
| **SPOWebAppServicePrincipal(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetIsolatedAppDomainsByAppId(IList<string> appIds)** | ClientResult<IDictionary<string, string>> |  |
| **RemoveAppsToDelete(IList<string> domainsToDelete)** | void |  |
| **Update()** | void |  |
| **UpdateSpfxClientSecret(string secretValue)** | void |  |
| **UpdateSpfxThirdPartyAppId(string appId)** | void |  |
| **UpdateSpfxThirdPartyIsolatedComponentFields(string catalogItemId, string apAppObjectId, string spObjectId, string appId)** | void |  |
| **UpdateSpfxThirdPartyIsolatedSecret(string servicePrincipalId, string secretValue)** | void |  |
## SPOWebAppServicePrincipalObjectPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration.Internal



### Fields

| Name | Type | Summary |
|---|---|---|
| **GrantManager** | string |  |
| **PermissionGrants** | string |  |
| **PermissionRequests** | string |  |
## SPOWebAppServicePrincipalPermissionGrant Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration.Internal

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ClientId** | string |  |
| **ConsentType** | string |  |
| **IsDomainIsolated** | bool |  |
| **ObjectId** | string |  |
| **PackageName** | string |  |
| **Resource** | string |  |
| **ResourceId** | string |  |
| **Scope** | string |  |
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
| **SPOWebAppServicePrincipalPermissionGrant(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **DeleteObject()** | void |  |
## SPOWebAppServicePrincipalPermissionGrantCollection Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration.Internal

Base class: ClientObjectCollection<[SPOWebAppServicePrincipalPermissionGrant](#spowebappserviceprincipalpermissiongrant-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [SPOWebAppServicePrincipalPermissionGrant](#spowebappserviceprincipalpermissiongrant-class) |  |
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
| **SPOWebAppServicePrincipalPermissionGrantCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetByObjectId(string objectId)** | [SPOWebAppServicePrincipalPermissionGrant](#spowebappserviceprincipalpermissiongrant-class) |  |
## SPOWebAppServicePrincipalPermissionGrantPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration.Internal



### Fields

| Name | Type | Summary |
|---|---|---|
| **ClientId** | string |  |
| **ConsentType** | string |  |
| **IsDomainIsolated** | string |  |
| **ObjectId** | string |  |
| **PackageName** | string |  |
| **Resource** | string |  |
| **ResourceId** | string |  |
| **Scope** | string |  |
## SPOWebAppServicePrincipalPermissionRequest Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration.Internal

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ClientComponentItemUniqueId** | string |  |
| **Id** | Guid |  |
| **IsDomainIsolated** | bool |  |
| **IsolatedDomainUrl** | string |  |
| **IsPreauthorizedPermission** | bool |  |
| **MultiTenantAppId** | string |  |
| **MultiTenantAppReplyUrl** | string |  |
| **PackageApproverName** | string |  |
| **PackageName** | string |  |
| **PackageVersion** | string |  |
| **Resource** | string |  |
| **ResourceId** | string |  |
| **Scope** | string |  |
| **TimeRequested** | DateTime |  |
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
| **SPOWebAppServicePrincipalPermissionRequest(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Approve()** | [SPOWebAppServicePrincipalPermissionGrant](#spowebappserviceprincipalpermissiongrant-class) |  |
| **Deny()** | void |  |
## SPOWebAppServicePrincipalPermissionRequestCollection Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration.Internal

Base class: ClientObjectCollection<[SPOWebAppServicePrincipalPermissionRequest](#spowebappserviceprincipalpermissionrequest-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [SPOWebAppServicePrincipalPermissionRequest](#spowebappserviceprincipalpermissionrequest-class) |  |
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
| **SPOWebAppServicePrincipalPermissionRequestCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **Approve(string resource, string scope)** | [SPOWebAppServicePrincipalPermissionGrant](#spowebappserviceprincipalpermissiongrant-class) |  |
| **GetById(Guid id)** | [SPOWebAppServicePrincipalPermissionRequest](#spowebappserviceprincipalpermissionrequest-class) |  |
## SPOWebAppServicePrincipalPermissionRequestPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration.Internal



### Fields

| Name | Type | Summary |
|---|---|---|
| **ClientComponentItemUniqueId** | string |  |
| **Id** | string |  |
| **IsDomainIsolated** | string |  |
| **IsolatedDomainUrl** | string |  |
| **IsPreauthorizedPermission** | string |  |
| **MultiTenantAppId** | string |  |
| **MultiTenantAppReplyUrl** | string |  |
| **PackageApproverName** | string |  |
| **PackageName** | string |  |
| **PackageVersion** | string |  |
| **Resource** | string |  |
| **ResourceId** | string |  |
| **Scope** | string |  |
| **TimeRequested** | string |  |
## SPOWebAppServicePrincipalPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantAdministration.Internal



### Fields

| Name | Type | Summary |
|---|---|---|
| **AccountEnabled** | string |  |
| **AppHelperId** | string |  |
| **AppId** | string |  |
| **AppsToDelete** | string |  |
| **ReplyUrls** | string |  |
| **ServicePrincipalObjectIds** | string |  |
## BlockDownloadLinksFileTypes Enum

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Values

| Name | Summary |
|---|---|
| **WebPreviewableFiles** |  |
| **ServerRenderedFilesOnly** |  |
## ExternalUser Class

Namespace: Microsoft.Online.SharePoint.TenantManagement

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AcceptedAs** | string |  |
| **DisplayName** | string |  |
| **InvitedAs** | string |  |
| **InvitedBy** | string |  |
| **IsCrossTenant** | bool |  |
| **LoginName** | string |  |
| **UniqueId** | string |  |
| **UserId** | int |  |
| **WhenCreated** | DateTime |  |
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
| **ExternalUser(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ExternalUserCollection Class

Namespace: Microsoft.Online.SharePoint.TenantManagement

Base class: ClientObjectCollection<[ExternalUser](#externaluser-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [ExternalUser](#externaluser-class) |  |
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
| **ExternalUserCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **GetById(string uniqueId)** | [ExternalUser](#externaluser-class) |  |
## ExternalUserPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Fields

| Name | Type | Summary |
|---|---|---|
| **AcceptedAs** | string |  |
| **DisplayName** | string |  |
| **InvitedAs** | string |  |
| **InvitedBy** | string |  |
| **IsCrossTenant** | string |  |
| **LoginName** | string |  |
| **UniqueId** | string |  |
| **UserId** | string |  |
| **WhenCreated** | string |  |
## GetExternalUsersResults Class

Namespace: Microsoft.Online.SharePoint.TenantManagement

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ExternalUserCollection** | [ExternalUserCollection](#externalusercollection-class) |  |
| **TotalUserCount** | int |  |
| **UserCollectionPosition** | int |  |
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
| **GetExternalUsersResults(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## GetExternalUsersResultsObjectPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Fields

| Name | Type | Summary |
|---|---|---|
| **ExternalUserCollection** | string |  |
## GetExternalUsersResultsPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Fields

| Name | Type | Summary |
|---|---|---|
| **TotalUserCount** | string |  |
| **UserCollectionPosition** | string |  |
## GroupCreationParams Class

Namespace: Microsoft.Online.SharePoint.TenantManagement

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Classification** | string |  |
| **CreationOptions** | string[] |  |
| **Description** | string |  |
| **Owners** | string[] |  |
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
| **GroupCreationParams(ClientRuntimeContext context)** |  |
| **GroupCreationParams(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## GroupCreationParamsPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Fields

| Name | Type | Summary |
|---|---|---|
| **Classification** | string |  |
| **CreationOptions** | string |  |
| **Description** | string |  |
| **Owners** | string |  |
## ImageTaggingChoice Enum

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Values

| Name | Summary |
|---|---|
| **Disabled** |  |
| **Basic** |  |
| **Enhanced** |  |
## ImportProfilePropertiesJobError Enum

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Values

| Name | Summary |
|---|---|
| **NoError** |  |
| **InternalError** |  |
| **DataFileNotExist** |  |
| **DataFileNotInTenant** |  |
| **DataFileTooBig** |  |
| **InvalidDataFile** |  |
| **ImportCompleteWithError** |  |
## ImportProfilePropertiesJobInfo Class

Namespace: Microsoft.Online.SharePoint.TenantManagement

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **Error** | [ImportProfilePropertiesJobError](#importprofilepropertiesjoberror-enum) |  |
| **ErrorMessage** | string |  |
| **JobId** | Guid |  |
| **LogFolderUri** | string |  |
| **SourceUri** | string |  |
| **State** | [ImportProfilePropertiesJobState](#importprofilepropertiesjobstate-enum) |  |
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
| **ImportProfilePropertiesJobInfo(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ImportProfilePropertiesJobInfoPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Fields

| Name | Type | Summary |
|---|---|---|
| **Error** | string |  |
| **ErrorMessage** | string |  |
| **JobId** | string |  |
| **LogFolderUri** | string |  |
| **SourceUri** | string |  |
| **State** | string |  |
## ImportProfilePropertiesJobState Enum

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Values

| Name | Summary |
|---|---|
| **Unknown** |  |
| **Submitted** |  |
| **Processing** |  |
| **Queued** |  |
| **Succeeded** |  |
| **Error** |  |
## ImportProfilePropertiesJobStatusCollection Class

Namespace: Microsoft.Online.SharePoint.TenantManagement

Base class: ClientObjectCollection<[ImportProfilePropertiesJobInfo](#importprofilepropertiesjobinfo-class)>



### Properties

| Name | Type | Summary |
|---|---|---|
| **Item** | [ImportProfilePropertiesJobInfo](#importprofilepropertiesjobinfo-class) |  |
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
| **ImportProfilePropertiesJobStatusCollection(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ImportProfilePropertiesUserIdType Enum

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Values

| Name | Summary |
|---|---|
| **Email** |  |
| **CloudId** |  |
| **PrincipalName** |  |
## MediaTranscriptionAutomaticFeaturesPolicyType Enum

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Values

| Name | Summary |
|---|---|
| **Enabled** |  |
| **Disabled** |  |
## MediaTranscriptionPolicyType Enum

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Values

| Name | Summary |
|---|---|
| **Enabled** |  |
| **Disabled** |  |
## Office365Tenant Class

Namespace: Microsoft.Online.SharePoint.TenantManagement

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **AddressbarLinkPermission** | Role |  |
| **AllowAnonymousMeetingParticipantsToAccessWhiteboards** | SharingState |  |
| **AllowCommentsTextOnEmailEnabled** | bool |  |
| **AllowDownloadingNonWebViewableFiles** | bool |  |
| **AllowedDomainListForSyncClient** | IList<Guid> |  |
| **AllowEditing** | bool |  |
| **AllowEveryoneExceptExternalUsersClaimInPrivateSite** | bool |  |
| **AllowGuestUserShareToUsersNotInSiteCollection** | bool |  |
| **AllowLegacyBrowserAuthProtocolsEnabledSetting** | bool |  |
| **AllowLimitedAccessOnUnmanagedDevices** | bool |  |
| **AllowOverrideForBlockUserInfoVisibility** | bool |  |
| **AllowSelectSecurityGroupsInSPSitesList** | IList<string> |  |
| **AllowSelectSGsInODBList** | IList<string> |  |
| **AllowSharingOutsideRestrictedAccessControlGroups** | bool |  |
| **AllowWebPropertyBagUpdateWhenDenyAddAndCustomizePagesIsEnabled** | bool |  |
| **AnyoneLinkTrackUsers** | bool |  |
| **AppAccessInformationBarriersAllowList** | Guid[] |  |
| **AppBypassInformationBarriers** | bool |  |
| **ApplyAppEnforcedRestrictionsToAdHocRecipients** | bool |  |
| **AppOnlyBypassPeoplePickerPolicies** | bool |  |
| **AuthContextResilienceMode** | SPResilienceModeType |  |
| **BccExternalSharingInvitations** | bool |  |
| **BccExternalSharingInvitationsList** | string |  |
| **BlockAccessOnUnmanagedDevices** | bool |  |
| **BlockAppAccessWithAuthenticationContext** | bool |  |
| **BlockDownloadFileTypeIds** | SPBlockDownloadFileTypeId[] |  |
| **BlockDownloadFileTypePolicy** | bool |  |
| **BlockDownloadLinksFileType** | [BlockDownloadLinksFileTypes](#blockdownloadlinksfiletypes-enum) |  |
| **BlockDownloadOfAllFilesForGuests** | bool |  |
| **BlockDownloadOfAllFilesOnUnmanagedDevices** | bool |  |
| **BlockDownloadOfViewableFilesForGuests** | bool |  |
| **BlockDownloadOfViewableFilesOnUnmanagedDevices** | bool |  |
| **BlockMacSync** | bool |  |
| **BlockUserInfoVisibility** | string |  |
| **BlockUserInfoVisibilityInOneDrive** | [TenantBrowseUserInfoPolicyValue](#tenantbrowseuserinfopolicyvalue-enum) |  |
| **BlockUserInfoVisibilityInSharePoint** | [TenantBrowseUserInfoPolicyValue](#tenantbrowseuserinfopolicyvalue-enum) |  |
| **BusinessConnectivityServiceDisabled** | bool |  |
| **CommentsOnFilesDisabled** | bool |  |
| **CommentsOnListItemsDisabled** | bool |  |
| **CommentsOnSitePagesDisabled** | bool |  |
| **ConditionalAccessPolicy** | [SPOConditionalAccessPolicyType](#spoconditionalaccesspolicytype-enum) |  |
| **ConditionalAccessPolicyErrorHelpLink** | string |  |
| **ContentTypeSyncSiteTemplatesList** | IEnumerable<string> |  |
| **CoreBlockGuestsAsSiteAdmin** | SharingState |  |
| **CoreDefaultLinkToExistingAccess** | bool |  |
| **CoreDefaultShareLinkRole** | Role |  |
| **CoreDefaultShareLinkScope** | SharingScope |  |
| **CoreLoopDefaultSharingLinkRole** | Role |  |
| **CoreLoopDefaultSharingLinkScope** | SharingScope |  |
| **CoreRequestFilesLinkEnabled** | bool |  |
| **CoreRequestFilesLinkExpirationInDays** | int |  |
| **CoreSharingCapability** | [SharingCapabilities](#sharingcapabilities-enum) |  |
| **CustomizedExternalSharingServiceUrl** | string |  |
| **DefaultContentCenterSite** | [SiteInfoForSitePicker](#siteinfoforsitepicker-class) |  |
| **DefaultLinkPermission** | [SharingPermissionType](#sharingpermissiontype-enum) |  |
| **DefaultODBMode** | string |  |
| **DefaultSharingLinkType** | [SharingLinkType](#sharinglinktype-enum) |  |
| **DenySelectSecurityGroupsInSPSitesList** | IList<string> |  |
| **DenySelectSGsInODBList** | IList<string> |  |
| **DisableAddToOneDrive** | bool |  |
| **DisableBackToClassic** | bool |  |
| **DisableCustomAppAuthentication** | bool |  |
| **DisabledModernListTemplateIds** | Guid[] |  |
| **DisableOutlookPSTVersionTrimming** | bool |  |
| **DisablePersonalListCreation** | bool |  |
| **DisableSpacesActivation** | bool |  |
| **DisableVivaConnectionsAnalytics** | bool |  |
| **DisplayStartASiteOption** | bool |  |
| **EmailAttestationEnabled** | bool |  |
| **EmailAttestationReAuthDays** | int |  |
| **EmailAttestationRequired** | bool |  |
| **EnableAutoExpirationVersionTrim** | bool |  |
| **EnableAutoNewsDigest** | bool |  |
| **EnableAzureADB2BIntegration** | bool |  |
| **EnableGuestSignInAcceleration** | bool |  |
| **EnablePromotedFileHandlers** | bool |  |
| **EnableRestrictedAccessControl** | bool |  |
| **ESignatureAppList** | IEnumerable<string> |  |
| **ESignatureEnabled** | bool |  |
| **ESignatureSiteInfoList** | IEnumerable<[SiteInfoForSitePicker](#siteinfoforsitepicker-class)> |  |
| **ESignatureSiteList** | IEnumerable<Guid> |  |
| **ESignatureSiteListFileName** | string |  |
| **ESignatureThirdPartyProviderInfoList** | IEnumerable<string> |  |
| **ESignatureThirdPartyProviderList** | IEnumerable<string> |  |
| **ESignatureThirdPartyProviderListFileName** | string |  |
| **ExcludedBlockDownloadGroupIds** | Guid[] |  |
| **ExcludedFileExtensionsForSyncClient** | IList<string> |  |
| **ExemptNativeUsersFromTenantLevelRestricedAccessControl** | bool |  |
| **ExpireVersionsAfterDays** | int |  |
| **ExternalServicesEnabled** | bool |  |
| **ExternalUserExpirationRequired** | bool |  |
| **ExternalUserExpireInDays** | int |  |
| **FileAnonymousLinkType** | AnonymousLinkType |  |
| **FilePickerExternalImageSearchEnabled** | bool |  |
| **FileVersionPolicyXml** | string |  |
| **FolderAnonymousLinkType** | AnonymousLinkType |  |
| **GetOrgAssets** | OrgAssets |  |
| **GuestSharingGroupAllowList** | string |  |
| **HasAdminCompletedCUConfiguration** | bool |  |
| **HideSyncButtonOnDocLib** | bool |  |
| **HideSyncButtonOnODB** | bool |  |
| **IBImplicitGroupBased** | bool |  |
| **ImageTaggingOption** | [ImageTaggingChoice](#imagetaggingchoice-enum) |  |
| **ImageTaggingSiteInfoList** | IEnumerable<[SiteInfoForSitePicker](#siteinfoforsitepicker-class)> |  |
| **ImageTaggingSiteList** | IEnumerable<Guid> |  |
| **ImageTaggingSiteListFileName** | string |  |
| **IncludeAtAGlanceInShareEmails** | bool |  |
| **InformationBarriersSuspension** | bool |  |
| **IPAddressAllowList** | string |  |
| **IPAddressEnforcement** | bool |  |
| **IPAddressWACTokenLifetime** | int |  |
| **IsUnmanagedSyncClientForTenantRestricted** | bool |  |
| **IsUnmanagedSyncClientRestrictionFlightEnabled** | bool |  |
| **LegacyAuthProtocolsEnabled** | bool |  |
| **LegacyBrowserAuthProtocolsEnabled** | bool |  |
| **LimitedAccessFileType** | [SPOLimitedAccessFileType](#spolimitedaccessfiletype-enum) |  |
| **MachineLearningCaptureEnabled** | bool |  |
| **MajorVersionLimit** | int |  |
| **MarkAllFilesAsSensitiveByDefault** | bool |  |
| **MassDeleteNotificationDisabled** | bool |  |
| **MassDeleteNotificationDisabledForODB** | bool |  |
| **MassDeleteNotificationDisabledForSPO** | bool |  |
| **MediaTranscription** | [MediaTranscriptionPolicyType](#mediatranscriptionpolicytype-enum) |  |
| **MediaTranscriptionAutomaticFeatures** | [MediaTranscriptionAutomaticFeaturesPolicyType](#mediatranscriptionautomaticfeaturespolicytype-enum) |  |
| **MobileFriendlyUrlEnabled** | bool |  |
| **MySitesPublicEnabled** | bool |  |
| **NotificationsInOneDriveForBusinessEnabled** | bool |  |
| **NotificationsInSharePointEnabled** | bool |  |
| **NotifyOwnersWhenItemsReshared** | bool |  |
| **ODBAccessRequests** | SharingState |  |
| **ODBMembersCanShare** | SharingState |  |
| **ODBSensitivityRefreshWindowInHours** | ushort |  |
| **ODBSharingCapability** | [SharingCapabilities](#sharingcapabilities-enum) |  |
| **OfficeClientADALDisabled** | bool |  |
| **OneDriveBlockGuestsAsSiteAdmin** | SharingState |  |
| **OneDriveDefaultLinkToExistingAccess** | bool |  |
| **OneDriveDefaultShareLinkRole** | Role |  |
| **OneDriveDefaultShareLinkScope** | SharingScope |  |
| **OneDriveForGuestsEnabled** | bool |  |
| **OneDriveLoopDefaultSharingLinkRole** | Role |  |
| **OneDriveLoopDefaultSharingLinkScope** | SharingScope |  |
| **OneDriveRequestFilesLinkEnabled** | bool |  |
| **OneDriveRequestFilesLinkExpirationInDays** | int |  |
| **OwnerAnonymousNotification** | bool |  |
| **PreventExternalUsersFromResharing** | bool |  |
| **ProvisionSharedWithEveryoneFolder** | bool |  |
| **PublicCdnAllowedFileTypes** | string |  |
| **PublicCdnEnabled** | bool |  |
| **PublicCdnOrigins** | IList<string> |  |
| **RecycleBinRetentionPeriod** | int |  |
| **ReduceTempTokenLifetimeEnabled** | bool |  |
| **ReduceTempTokenLifetimeValue** | int |  |
| **RequireAnonymousLinksExpireInDays** | int |  |
| **RestrictedAccessControlForOneDriveErrorHelpLink** | string |  |
| **RestrictedAccessControlforSitesErrorHelpLink** | string |  |
| **SearchResolveExactEmailOrUPN** | bool |  |
| **SelfServiceSiteCreationDisabled** | bool |  |
| **SharingAllowedDomainList** | string |  |
| **SharingBlockedDomainList** | string |  |
| **SharingCapability** | [SharingCapabilities](#sharingcapabilities-enum) |  |
| **SharingDomainRestrictionMode** | [SharingDomainRestrictionModes](#sharingdomainrestrictionmodes-enum) |  |
| **ShowAllUsersClaim** | bool |  |
| **ShowEveryoneClaim** | bool |  |
| **ShowEveryoneExceptExternalUsersClaim** | bool |  |
| **ShowNGSCDialogForSyncOnODB** | bool |  |
| **ShowOpenInDesktopOptionForSyncedFiles** | bool |  |
| **ShowPeoplePickerGroupSuggestionsForIB** | bool |  |
| **ShowPeoplePickerSuggestionsForGuestUsers** | bool |  |
| **SignInAccelerationDomain** | string |  |
| **SiteOwnerManageLegacyServicePrincipalEnabled** | bool |  |
| **SocialBarOnSitePagesDisabled** | bool |  |
| **SPJitDlpPolicyData** | SPJitDlpPolicyData |  |
| **StartASiteFormUrl** | string |  |
| **StopNew2010Workflows** | bool |  |
| **StopNew2013Workflows** | bool |  |
| **StreamLaunchConfig** | int |  |
| **StreamLaunchConfigLastUpdated** | DateTime |  |
| **StreamLaunchConfigUpdateCount** | int |  |
| **SyncPrivacyProfileProperties** | bool |  |
| **SyntexBillingSubscriptionSettings** | [SyntexBillingContext](#syntexbillingcontext-class) |  |
| **SyntexInternalFeatureFlags** | IDictionary<string, bool> |  |
| **SyntexMediaAnalyticsSettings** | [SyntexPremiumFeatureSettings](#syntexpremiumfeaturesettings-class) |  |
| **SyntexPaygFeatureActivations** | IDictionary<string, string> |  |
| **SyntexPlaybackTranscriptTranslationSettings** | [SyntexPremiumFeatureSettings](#syntexpremiumfeaturesettings-class) |  |
| **SyntexPowerAppsEnvironmentsContext** | [SyntexPowerAppsEnvironmentsContext](#syntexpowerappsenvironmentscontext-class) |  |
| **TlsTokenBindingPolicyValue** | [SPOTlsTokenBindingPolicyValue](#spotlstokenbindingpolicyvalue-enum) |  |
| **UseFindPeopleInPeoplePicker** | bool |  |
| **UsePersistentCookiesForExplorerView** | bool |  |
| **ViewersCanCommentOnMediaDisabled** | bool |  |
| **ViewInFileExplorerEnabled** | bool |  |
| **WhoCanShareAllowList** | string |  |
| **Workflow2010Disabled** | bool |  |
| **Workflows2013State** | [Workflows2013State](#workflows2013state-enum) |  |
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
| **Office365Tenant(ClientRuntimeContext context)** |  |
| **Office365Tenant(ClientRuntimeContext context, ObjectPath objectPath)** |  |
### Methods

| Name | Returns | Summary |
|---|---|---|
| **AddPublicCdnOrigin(string origin)** | void |  |
| **AddSdnProvider(string identifier, string license)** | void |  |
| **AddTenantCdnOrigin([SPOTenantCdnType](#spotenantcdntype-enum) cdnType, string originUrl)** | void |  |
| **AddTenantTheme(string name, string themeJson)** | ClientResult<bool> |  |
| **AddToOrgAssetsLibAndCdn([SPOTenantCdnType](#spotenantcdntype-enum) cdnType, ResourcePath libUrl, ResourcePath thumbnailUrl, OrgAssetType orgAssetType, bool defaultOriginAdded)** | void |  |
| **AddToOrgAssetsWithConfig([SPOTenantCdnType](#spotenantcdntype-enum) cdnType, ResourcePath libUrl, ResourcePath thumbnailUrl, OrgAssetType orgAssetType, bool defaultOriginAdded, OrgAssetsLibraryConfigParam configParam)** | void |  |
| **CreateGroupForSite(string siteUrl, string displayName, string alias, bool isPublic, [GroupCreationParams](#groupcreationparams-class) optionalParams)** | void |  |
| **CreateTenantCdnDefaultOrigins([SPOTenantCdnType](#spotenantcdntype-enum) cdnType)** | void |  |
| **DeleteImportProfilePropertiesJob(Guid jobId)** | ClientResult<bool> |  |
| **DeleteTenantTheme(string name)** | void |  |
| **DisableSharingForNonOwnersOfSite(string siteUrl)** | void |  |
| **GetAllTenantThemes()** | ClientObjectList<[ThemeProperties](#themeproperties-class)> |  |
| **GetCustomFontsMinorVersion(ResourcePath libUrl)** | ClientResult<int> |  |
| **GetExternalUsers(int position, int pageSize, string filter, [SortOrder](#sortorder-enum) sortOrder)** | [GetExternalUsersResults](#getexternalusersresults-class) |  |
| **GetExternalUsersForSite(string siteUrl, int position, int pageSize, string filter, [SortOrder](#sortorder-enum) sortOrder)** | [GetExternalUsersResults](#getexternalusersresults-class) |  |
| **GetExternalUsersWithSortBy(int position, int pageSize, string filter, string sortPropertyName, [SortOrder](#sortorder-enum) sortOrder)** | [GetExternalUsersResults](#getexternalusersresults-class) |  |
| **GetHideDefaultThemes()** | ClientResult<bool> |  |
| **GetIdleSessionSignOutForUnmanagedDevices()** | ClientResult<string> |  |
| **GetImportProfilePropertyJob(Guid jobId)** | [ImportProfilePropertiesJobInfo](#importprofilepropertiesjobinfo-class) |  |
| **GetImportProfilePropertyJobs()** | [ImportProfilePropertiesJobStatusCollection](#importprofilepropertiesjobstatuscollection-class) |  |
| **GetPowerAppsEnvironmentList(Site rootSite)** | IEnumerable<[PowerAppsEnvironment](#powerappsenvironment-class)> |  |
| **GetTenantCdnEnabled([SPOTenantCdnType](#spotenantcdntype-enum) cdnType)** | ClientResult<bool> |  |
| **GetTenantCdnOrigins([SPOTenantCdnType](#spotenantcdntype-enum) cdnType)** | IList<string> |  |
| **GetTenantCdnPolicies([SPOTenantCdnType](#spotenantcdntype-enum) cdnType)** | IList<string> |  |
| **GetTenantTheme(string name)** | [ThemeProperties](#themeproperties-class) |  |
| **IncrementCustomFontsMinorVersion(ResourcePath libUrl)** | void |  |
| **IsSharingDisabledForNonOwnersOfSite(string siteUrl)** | ClientResult<bool> |  |
| **LogCustomFontsLargeUpload(int numCatalogs, int numFonts, int totalExpectedFiles)** | void |  |
| **QueueImportProfileProperties([ImportProfilePropertiesUserIdType](#importprofilepropertiesuseridtype-enum) idType, string sourceDataIdProperty, IDictionary<string, string> propertyMap, string sourceUri)** | ClientResult<Guid> |  |
| **RemoveExternalUsers(string[] uniqueIds)** | [RemoveExternalUsersResults](#removeexternalusersresults-class) |  |
| **RemoveFromOrgAssets(ResourcePath libUrl, Guid listId)** | void |  |
| **RemoveFromOrgAssetsAndCdn(bool remove, [SPOTenantCdnType](#spotenantcdntype-enum) cdnType, ResourcePath libUrl)** | void |  |
| **RemovePreviousCustomFontUpload(IList<string> majVersions, ResourcePath libUrl)** | void |  |
| **RemovePublicCdnOrigin(string originId)** | void |  |
| **RemoveSdnProvider()** | void |  |
| **RemoveTenantCdnOrigin([SPOTenantCdnType](#spotenantcdntype-enum) cdnType, string originUrl)** | void |  |
| **RevokeAllUserSessions(string userName)** | [SPOUserSessionRevocationResult](#spousersessionrevocationresult-class) |  |
| **RevokeAllUserSessionsByPuid(IList<string> puidList)** | ClientObjectList<[SPOUserSessionRevocationResult](#spousersessionrevocationresult-class)> |  |
| **SetBlockDownloadFileTypePolicyData(bool blockDownloadFileTypePolicy, SPBlockDownloadFileTypeId[] fileTypeIds, Guid[] excludedBlockDownloadGroupIds)** | void |  |
| **SetBlockDownloadFileTypePolicyExclusionList(Guid[] excludedBlockDownloadGroupIds)** | void |  |
| **SetHideDefaultThemes(bool hideDefaultThemes)** | ClientResult<bool> |  |
| **SetIdleSessionSignOutForUnmanagedDevices(bool enabled, TimeSpan warnAfter, TimeSpan signOutAfter)** | ClientResult<bool> |  |
| **SetJitDlpPolicyData(bool markAllFilesAsSensitiveByDefault, ushort odbSensitivityRefreshWindowInHours, JITDlpExecutionMode executionMode)** | void |  |
| **SetOrgAssetsLib(ResourcePath libUrl, ResourcePath thumbnailUrl, OrgAssetType orgAssetType)** | void |  |
| **SetOrgAssetsLibWithConfig(ResourcePath libUrl, ResourcePath thumbnailUrl, OrgAssetType orgAssetType, OrgAssetsLibraryConfigParam configParam)** | void |  |
| **SetTenantCdnEnabled([SPOTenantCdnType](#spotenantcdntype-enum) cdnType, bool isEnabled)** | void |  |
| **SetTenantCdnPolicy([SPOTenantCdnType](#spotenantcdntype-enum) cdnType, [SPOTenantCdnPolicyType](#spotenantcdnpolicytype-enum) policy, string policyValue)** | void |  |
| **SyncAadB2BManagementPolicy()** | void |  |
| **UpdateTenantTheme(string name, string themeJson)** | ClientResult<bool> |  |
| **UploadCustomFontsAndCatalogLib(IList<CustomFontsResource> customFontFiles, ResourcePath libUrl)** | ClientResult<bool> |  |
## Office365TenantPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Fields

| Name | Type | Summary |
|---|---|---|
| **AddressbarLinkPermission** | string |  |
| **AllowAnonymousMeetingParticipantsToAccessWhiteboards** | string |  |
| **AllowCommentsTextOnEmailEnabled** | string |  |
| **AllowDownloadingNonWebViewableFiles** | string |  |
| **AllowedDomainListForSyncClient** | string |  |
| **AllowEditing** | string |  |
| **AllowEveryoneExceptExternalUsersClaimInPrivateSite** | string |  |
| **AllowGuestUserShareToUsersNotInSiteCollection** | string |  |
| **AllowLegacyBrowserAuthProtocolsEnabledSetting** | string |  |
| **AllowLimitedAccessOnUnmanagedDevices** | string |  |
| **AllowOverrideForBlockUserInfoVisibility** | string |  |
| **AllowSelectSecurityGroupsInSPSitesList** | string |  |
| **AllowSelectSGsInODBList** | string |  |
| **AllowSharingOutsideRestrictedAccessControlGroups** | string |  |
| **AllowWebPropertyBagUpdateWhenDenyAddAndCustomizePagesIsEnabled** | string |  |
| **AnyoneLinkTrackUsers** | string |  |
| **AppAccessInformationBarriersAllowList** | string |  |
| **AppBypassInformationBarriers** | string |  |
| **ApplyAppEnforcedRestrictionsToAdHocRecipients** | string |  |
| **AppOnlyBypassPeoplePickerPolicies** | string |  |
| **AuthContextResilienceMode** | string |  |
| **BccExternalSharingInvitations** | string |  |
| **BccExternalSharingInvitationsList** | string |  |
| **BlockAccessOnUnmanagedDevices** | string |  |
| **BlockAppAccessWithAuthenticationContext** | string |  |
| **BlockDownloadFileTypeIds** | string |  |
| **BlockDownloadFileTypePolicy** | string |  |
| **BlockDownloadLinksFileType** | string |  |
| **BlockDownloadOfAllFilesForGuests** | string |  |
| **BlockDownloadOfAllFilesOnUnmanagedDevices** | string |  |
| **BlockDownloadOfViewableFilesForGuests** | string |  |
| **BlockDownloadOfViewableFilesOnUnmanagedDevices** | string |  |
| **BlockMacSync** | string |  |
| **BlockUserInfoVisibility** | string |  |
| **BlockUserInfoVisibilityInOneDrive** | string |  |
| **BlockUserInfoVisibilityInSharePoint** | string |  |
| **BusinessConnectivityServiceDisabled** | string |  |
| **CommentsOnFilesDisabled** | string |  |
| **CommentsOnListItemsDisabled** | string |  |
| **CommentsOnSitePagesDisabled** | string |  |
| **ConditionalAccessPolicy** | string |  |
| **ConditionalAccessPolicyErrorHelpLink** | string |  |
| **ContentTypeSyncSiteTemplatesList** | string |  |
| **CoreBlockGuestsAsSiteAdmin** | string |  |
| **CoreDefaultLinkToExistingAccess** | string |  |
| **CoreDefaultShareLinkRole** | string |  |
| **CoreDefaultShareLinkScope** | string |  |
| **CoreLoopDefaultSharingLinkRole** | string |  |
| **CoreLoopDefaultSharingLinkScope** | string |  |
| **CoreRequestFilesLinkEnabled** | string |  |
| **CoreRequestFilesLinkExpirationInDays** | string |  |
| **CoreSharingCapability** | string |  |
| **CustomizedExternalSharingServiceUrl** | string |  |
| **DefaultContentCenterSite** | string |  |
| **DefaultLinkPermission** | string |  |
| **DefaultODBMode** | string |  |
| **DefaultSharingLinkType** | string |  |
| **DenySelectSecurityGroupsInSPSitesList** | string |  |
| **DenySelectSGsInODBList** | string |  |
| **DisableAddToOneDrive** | string |  |
| **DisableBackToClassic** | string |  |
| **DisableCustomAppAuthentication** | string |  |
| **DisabledModernListTemplateIds** | string |  |
| **DisableOutlookPSTVersionTrimming** | string |  |
| **DisablePersonalListCreation** | string |  |
| **DisableSpacesActivation** | string |  |
| **DisableVivaConnectionsAnalytics** | string |  |
| **DisplayStartASiteOption** | string |  |
| **EmailAttestationEnabled** | string |  |
| **EmailAttestationReAuthDays** | string |  |
| **EmailAttestationRequired** | string |  |
| **EnableAutoExpirationVersionTrim** | string |  |
| **EnableAutoNewsDigest** | string |  |
| **EnableAzureADB2BIntegration** | string |  |
| **EnableGuestSignInAcceleration** | string |  |
| **EnablePromotedFileHandlers** | string |  |
| **EnableRestrictedAccessControl** | string |  |
| **ESignatureAppList** | string |  |
| **ESignatureEnabled** | string |  |
| **ESignatureSiteInfoList** | string |  |
| **ESignatureSiteList** | string |  |
| **ESignatureSiteListFileName** | string |  |
| **ESignatureThirdPartyProviderInfoList** | string |  |
| **ESignatureThirdPartyProviderList** | string |  |
| **ESignatureThirdPartyProviderListFileName** | string |  |
| **ExcludedBlockDownloadGroupIds** | string |  |
| **ExcludedFileExtensionsForSyncClient** | string |  |
| **ExemptNativeUsersFromTenantLevelRestricedAccessControl** | string |  |
| **ExpireVersionsAfterDays** | string |  |
| **ExternalServicesEnabled** | string |  |
| **ExternalUserExpirationRequired** | string |  |
| **ExternalUserExpireInDays** | string |  |
| **FileAnonymousLinkType** | string |  |
| **FilePickerExternalImageSearchEnabled** | string |  |
| **FileVersionPolicyXml** | string |  |
| **FolderAnonymousLinkType** | string |  |
| **GetOrgAssets** | string |  |
| **GuestSharingGroupAllowList** | string |  |
| **HasAdminCompletedCUConfiguration** | string |  |
| **HideSyncButtonOnDocLib** | string |  |
| **HideSyncButtonOnODB** | string |  |
| **IBImplicitGroupBased** | string |  |
| **ImageTaggingOption** | string |  |
| **ImageTaggingSiteInfoList** | string |  |
| **ImageTaggingSiteList** | string |  |
| **ImageTaggingSiteListFileName** | string |  |
| **IncludeAtAGlanceInShareEmails** | string |  |
| **InformationBarriersSuspension** | string |  |
| **IPAddressAllowList** | string |  |
| **IPAddressEnforcement** | string |  |
| **IPAddressWACTokenLifetime** | string |  |
| **IsUnmanagedSyncClientForTenantRestricted** | string |  |
| **IsUnmanagedSyncClientRestrictionFlightEnabled** | string |  |
| **LegacyAuthProtocolsEnabled** | string |  |
| **LegacyBrowserAuthProtocolsEnabled** | string |  |
| **LimitedAccessFileType** | string |  |
| **MachineLearningCaptureEnabled** | string |  |
| **MajorVersionLimit** | string |  |
| **MarkAllFilesAsSensitiveByDefault** | string |  |
| **MassDeleteNotificationDisabled** | string |  |
| **MassDeleteNotificationDisabledForODB** | string |  |
| **MassDeleteNotificationDisabledForSPO** | string |  |
| **MediaTranscription** | string |  |
| **MediaTranscriptionAutomaticFeatures** | string |  |
| **MobileFriendlyUrlEnabled** | string |  |
| **MySitesPublicEnabled** | string |  |
| **NotificationsInOneDriveForBusinessEnabled** | string |  |
| **NotificationsInSharePointEnabled** | string |  |
| **NotifyOwnersWhenItemsReshared** | string |  |
| **ODBAccessRequests** | string |  |
| **ODBMembersCanShare** | string |  |
| **ODBSensitivityRefreshWindowInHours** | string |  |
| **ODBSharingCapability** | string |  |
| **OfficeClientADALDisabled** | string |  |
| **OneDriveBlockGuestsAsSiteAdmin** | string |  |
| **OneDriveDefaultLinkToExistingAccess** | string |  |
| **OneDriveDefaultShareLinkRole** | string |  |
| **OneDriveDefaultShareLinkScope** | string |  |
| **OneDriveForGuestsEnabled** | string |  |
| **OneDriveLoopDefaultSharingLinkRole** | string |  |
| **OneDriveLoopDefaultSharingLinkScope** | string |  |
| **OneDriveRequestFilesLinkEnabled** | string |  |
| **OneDriveRequestFilesLinkExpirationInDays** | string |  |
| **OwnerAnonymousNotification** | string |  |
| **PreventExternalUsersFromResharing** | string |  |
| **ProvisionSharedWithEveryoneFolder** | string |  |
| **PublicCdnAllowedFileTypes** | string |  |
| **PublicCdnEnabled** | string |  |
| **PublicCdnOrigins** | string |  |
| **RecycleBinRetentionPeriod** | string |  |
| **ReduceTempTokenLifetimeEnabled** | string |  |
| **ReduceTempTokenLifetimeValue** | string |  |
| **RequireAnonymousLinksExpireInDays** | string |  |
| **RestrictedAccessControlForOneDriveErrorHelpLink** | string |  |
| **RestrictedAccessControlforSitesErrorHelpLink** | string |  |
| **SearchResolveExactEmailOrUPN** | string |  |
| **SelfServiceSiteCreationDisabled** | string |  |
| **SharingAllowedDomainList** | string |  |
| **SharingBlockedDomainList** | string |  |
| **SharingCapability** | string |  |
| **SharingDomainRestrictionMode** | string |  |
| **ShowAllUsersClaim** | string |  |
| **ShowEveryoneClaim** | string |  |
| **ShowEveryoneExceptExternalUsersClaim** | string |  |
| **ShowNGSCDialogForSyncOnODB** | string |  |
| **ShowOpenInDesktopOptionForSyncedFiles** | string |  |
| **ShowPeoplePickerGroupSuggestionsForIB** | string |  |
| **ShowPeoplePickerSuggestionsForGuestUsers** | string |  |
| **SignInAccelerationDomain** | string |  |
| **SiteOwnerManageLegacyServicePrincipalEnabled** | string |  |
| **SocialBarOnSitePagesDisabled** | string |  |
| **SPJitDlpPolicyData** | string |  |
| **StartASiteFormUrl** | string |  |
| **StopNew2010Workflows** | string |  |
| **StopNew2013Workflows** | string |  |
| **StreamLaunchConfig** | string |  |
| **StreamLaunchConfigLastUpdated** | string |  |
| **StreamLaunchConfigUpdateCount** | string |  |
| **SyncPrivacyProfileProperties** | string |  |
| **SyntexBillingSubscriptionSettings** | string |  |
| **SyntexInternalFeatureFlags** | string |  |
| **SyntexMediaAnalyticsSettings** | string |  |
| **SyntexPaygFeatureActivations** | string |  |
| **SyntexPlaybackTranscriptTranslationSettings** | string |  |
| **SyntexPowerAppsEnvironmentsContext** | string |  |
| **TlsTokenBindingPolicyValue** | string |  |
| **UseFindPeopleInPeoplePicker** | string |  |
| **UsePersistentCookiesForExplorerView** | string |  |
| **ViewersCanCommentOnMediaDisabled** | string |  |
| **ViewInFileExplorerEnabled** | string |  |
| **WhoCanShareAllowList** | string |  |
| **Workflow2010Disabled** | string |  |
| **Workflows2013State** | string |  |
## RemoveExternalUsersResults Class

Namespace: Microsoft.Online.SharePoint.TenantManagement

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **RemoveFailed** | string[] |  |
| **RemoveSucceeded** | string[] |  |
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
| **RemoveExternalUsersResults(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## RemoveExternalUsersResultsPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Fields

| Name | Type | Summary |
|---|---|---|
| **RemoveFailed** | string |  |
| **RemoveSucceeded** | string |  |
## SensitiveByDefaultState Enum

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Values

| Name | Summary |
|---|---|
| **AllowExternalSharing** |  |
| **BlockExternalSharing** |  |
## SharingCapabilities Enum

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Values

| Name | Summary |
|---|---|
| **Disabled** |  |
| **ExternalUserSharingOnly** |  |
| **ExternalUserAndGuestSharing** |  |
| **ExistingExternalUserSharingOnly** |  |
## SharingDomainRestrictionModes Enum

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **AllowList** |  |
| **BlockList** |  |
## SharingLinkType Enum

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Direct** |  |
| **Internal** |  |
| **AnonymousAccess** |  |
## SharingPermissionType Enum

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **View** |  |
| **Edit** |  |
## SharingRole Enum

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **View** |  |
| **Edit** |  |
| **Review** |  |
| **RestrictedView** |  |
## SortOrder Enum

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Values

| Name | Summary |
|---|---|
| **Ascending** |  |
| **Descending** |  |
## SpecialCharactersState Enum

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Values

| Name | Summary |
|---|---|
| **NoPreference** |  |
| **Allowed** |  |
| **Disallowed** |  |
## SPOAuthenticationContextPolicyAccessType Enum

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Values

| Name | Summary |
|---|---|
| **AllowLimitedAccess** |  |
| **BlockAccess** |  |
## SPOConditionalAccessPolicyType Enum

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Values

| Name | Summary |
|---|---|
| **AllowFullAccess** |  |
| **AllowLimitedAccess** |  |
| **BlockAccess** |  |
| **AuthenticationContext** |  |
## SPOLimitedAccessFileType Enum

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Values

| Name | Summary |
|---|---|
| **OfficeOnlineFilesOnly** |  |
| **WebPreviewableFiles** |  |
| **OtherFiles** |  |
## SPOTlsTokenBindingPolicyValue Enum

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Values

| Name | Summary |
|---|---|
| **None** |  |
| **Audit** |  |
| **PassiveEnforcement** |  |
| **StrictEnforcement** |  |
## SPOUserSessionRevocationResult Class

Namespace: Microsoft.Online.SharePoint.TenantManagement

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **State** | [SPOUserSessionRevocationState](#spousersessionrevocationstate-enum) |  |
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
| **SPOUserSessionRevocationResult(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## SPOUserSessionRevocationResultPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Fields

| Name | Type | Summary |
|---|---|---|
| **State** | string |  |
## SPOUserSessionRevocationState Enum

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Values

| Name | Summary |
|---|---|
| **FeatureDisabled** |  |
| **UserNotFound** |  |
| **Failure** |  |
| **NonInstantaneousSuccess** |  |
| **InstantaneousSuccess** |  |
## StreamLaunchConfigValues Enum

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Values

| Name | Summary |
|---|---|
| **Classic** |  |
| **LetMSDecide** |  |
| **NewTenant** |  |
| **StreamOnSharepoint** |  |
## ThemeProperties Class

Namespace: Microsoft.Online.SharePoint.TenantManagement

Base class: ClientObject



### Properties

| Name | Type | Summary |
|---|---|---|
| **ColorPairsJson** | string |  |
| **Editable** | bool |  |
| **IsInverted** | bool |  |
| **Name** | string |  |
| **Palette** | IDictionary<string, string> |  |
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
| **ThemeProperties(ClientRuntimeContext context, ObjectPath objectPath)** |  |
## ThemePropertiesPropertyNames Class

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Fields

| Name | Type | Summary |
|---|---|---|
| **ColorPairsJson** | string |  |
| **Editable** | string |  |
| **IsInverted** | string |  |
| **Name** | string |  |
| **Palette** | string |  |
## Workflows2013State Enum

Namespace: Microsoft.Online.SharePoint.TenantManagement



### Values

| Name | Summary |
|---|---|
| **Disabled** |  |
| **Configuring** |  |
| **Enabled** |  |
| **Retired** |  |
