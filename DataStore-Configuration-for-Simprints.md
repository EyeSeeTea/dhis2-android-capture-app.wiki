# Data store Configuration for Simprints

This document describes all available parameters in the Datastore configuration for Simprints integration (namespace: `simprints/config`).

## Parameters

### biometricsMode
Configure which biometric operations are enabled for the linked program. "full" enables all three (Enrol, ID, and verify), "limited" enables only verification and ID, and "zero" disables all biometric functions.

**Possible values:**
- `full`: Enables all biometric operations (enrollment, identification, and verification)
- `limited`: Enables only verification and identification (no enrollment)
- `zero`: Disables all biometric functions

### orgUnitGroup
Identifier of the organization unit group associated with this configuration. Used to automatically select the correct biometric configuration based on the user's organization unit groups. If the value is "default" (lowercase), this configuration is used as the default configuration when no specific match is found.

It's important to highlight that program has high priority over orgUnitGroup to select configuration to use.

### projectId
Simprints project identifier used to initialize the biometric client. This ID is passed to the Simprints SDK to associate all biometric operations with the correct project on the Simprints platform.

### confidenceScoreFilter
Minimum confidence score required to consider a biometric match valid. Used as a filter in Simprints identification and verification operations. Only matches that exceed this confidence threshold are returned.

### icon (Not used currently)
Name of the icon to display in the user interface for biometric operations. Valid values correspond to the names of icons available in the `BiometricsIcon` enumeration. If not specified or the value is invalid, the default "FINGERPRINT" icon is used.

### lastVerificationDuration
Duration in minutes during which a successful biometric verification is considered valid. If more time has passed since the last successful verification, a new verification will be required before allowing certain operations. A value of 0 or null indicates no time restriction.

### lastDeclinedEnrolDuration
Duration in minutes that must elapse after an enrollment rejection before allowing a new biometric enrollment attempt. This helps prevent immediate repeated attempts after a rejection. A value of 0 or null disables this restriction.

### program
UID of the DHIS2 program associated with this biometric configuration. When a specific program is selected, the system automatically searches for a configuration that matches this program. If found, that configuration takes priority over configurations based on organization unit groups.

### orgUnitLevelAsModuleId
Organization unit level to use as moduleId in Simprints. This value must be negative (less than 0) to be valid. The moduleId is used to organize and filter biometric data in Simprints according to the organization unit hierarchy. If the value is null or greater than 0, the default value 0 is used.

### ageThresholdMonths
Age threshold in months used to avoid register biometrics for infants. People with an age (calculated from date of birth) less than this threshold will not be able to register a biometrics. 

### dateOfBirthAttribute
UID of the tracked entity attribute that contains the date of birth. This attribute is used to calculate age in months and apply the `ageThresholdMonths` filter. The system searches for this attribute in the tracked entity data to determine whether a person should be included or excluded from biometric operations based on their age.

### enableIdentificationForTET
UID of the tracked entity type (Tracked Entity Type) for which biometric identification is enabled when the mode is "limited". When `biometricsMode` is set to "limited", normally only verification is available. However, if this parameter contains the UID of a specific tracked entity type, identification will also be enabled for that entity type, allowing biometric searches in addition to verifications.

