## Differences found in API calls

- 2.31: Added dataStore sharing settings (``/api/sharing?type=dataStore&id=<uid>``)

- 2.32: Added ``assignedUser`` property to an event and ``assignedUserMode``/``assignedUser`` filters to API call

- 2.32: Added ``eventFilters``, ``relationships`` and ``potentialDuplicates`` (TEI) endpoints

- 2.33: Added ``dataApprovals/multiple`` endpoint

- 2.33: Added ``events/files`` endpoint

- 2.34: Added ``visualizations`` enpoint, deprecates `charts` and `reportTables` APIs

- 2.35: Added new filtering query parameter named *restrictToCaptureScope*. Only those metadata objects that are either unassigned to any organisation units or those that are assigned explicitly to the logged in users capture scope org units will be returned in the response. This filtering parameter can be used for any metadata that has organisation units association with it.

- 2.35: Added new ``userLookup`` endpoint. The user lookup API provides an endpoint for retrieving users where the response contains a minimal set of information. It does not require a specific authority and is suitable  for allowing clients to look up information such as user first and surname,  without exposing potentially sensitive user information.

- 2.35: Removed ``me/inbox``, ``me/user-account``, ``me/organisationUnits``, ``me/dataSets``, and ``/me/programs`` endpoints

## Differences found as per metadata

- Generic (Organisation Unit, DataSet, DataSet.compulsoryDataElementOperands, Indicator, Program, ProgramStage, ProgramStageSection, Dashboard, MapView, Constant, Option, CategoryOption, Catgegory, CategoryOptionCombo, EventChart, Chart, EventReport, ProgramIndicator, Map)

	- 2.32: Added ``displayFormName``
	
- Generic (Organisation Unit, DataSet, DataSet.compulsoryDataElementOperands, DataElement, Indicator, CategoryOption, CategoryOptionCombo, ProgramIndicator)
	
	- 2.35: Added ``periodOffset`` 

- Organisation Unit

	- 2.32: Removed ``featureType`` and ``coordinates``
	- 2.32: Added ``geometry.type`` and ``geometry.coordinates``
	
- DataSet

	- 2.32: Added ``compulsoryDataElementOperands.aggregationType``
	
- DataElement

	- 2.33: Removed ``attributeValues.lastUpdated`` and `` attributeValues.created``
	
- Indicator

	- 2.32: Added ``displayNumeratorDescription`` and ``displayDenominatorDescription``
	
- Program

	- 2.31: Removed ``captureCoordinates`` and add instead ``featureType``, false -> NONE. true -> POINT. POLYGON -> false
	
- ProgramStage

	- 2.31: Removed ``validCompleteOnly`` and added ``validationStrategy``
	- 2.32: Added ``enableUserAssignment``
	
- Dashboard

	- 2.34: Added prop visualization
	
- MapView

	- 2.32: Added ``filterDimensions``
	- 2.33: Added ``renderingStrategy``
	- 2.34: Added ``digitGroupSeparator``
	- 2.35: Added ``thematicMapType``
	
- User

	- 2.35: Added ``userCredentials.uuid``
	
- EventChart and Chart

	- 2.31: Added ``yearlySeries``
	- 2.34: Added ``digitGroupSeparator``
	
- ProgramRuleAction

	- 2.34: Added ``evaluationTime`` and ``evaluationEnvironments``
	
- Map

	- 2.32: Change ``mapView`` was a Ref and now it is bundled inside (does it matter on import?) -> Includes all changes of ``mapViews`` from 2.32 onwards

- Report

	- 2.34: Renamed ``reportTable`` into ``visualization``
	- 2.34: Renamed ``reportParams.paramGrandParentOrganisationUnit`` into ``reportParams.grandParentOrganisationUnit``
	- 2.34: Renamed ``reportParams.paramParentOrganisationUnit`` into ``reportParams.parentOrganisationUnit``
	- 2.34: Renamed ``reportParams.paramReportingPeriod`` into ``reportParams.reportingPeriod``
	- 2.34: Renamed ``reportParams.paramOrganisationUnit`` into ``reportParams.organisationUnit``