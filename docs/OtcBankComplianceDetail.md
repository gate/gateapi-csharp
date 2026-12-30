
# Io.Gate.GateApi.Model.OtcBankComplianceDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BankId** | **string** | Bank ID as a decimal string. | 
**CurrentBankId** | **string** | Current effective bank ID after a successful replacement. | [optional] 
**BankAccountName** | **string** | Bank account holder name in plain UTF-8. | [optional] 
**BankName** | **string** | Bank name | [optional] 
**BankCountry** | **string** | Bank country or region identifier. | [optional] 
**BankCountryName** | **string** | Bank country or region name. | [optional] 
**BankAddress** | **string** | Bank address | [optional] 
**Iban** | **string** | Masked account number or IBAN. Omit it on resubmission if unchanged; submit the full account number when changed. | [optional] 
**IbanMasked** | **string** | Masked account number, displayed consistently with iban. | [optional] 
**Swift** | **string** | Bank SWIFT/BIC. | [optional] 
**RemittanceLineNumber** | **string** | Routing number; may be empty. | [optional] 
**AgentBankName** | **string** | Intermediary bank name; may be empty. | [optional] 
**AgentBankSwift** | **string** | Intermediary bank SWIFT; may be empty. | [optional] 
**Status** | **int** | 1&#x3D;approved; 2&#x3D;pending; 3&#x3D;editing; 90&#x3D;invalid; 99&#x3D;rejected or an old replaced record; 100&#x3D;deleted. | 
**IsDefault** | **int** | 0&#x3D;not default; 1&#x3D;default. | [optional] 
**IsSameNameAccount** | **int** | 0&#x3D;non-same-name; 1&#x3D;same-name, determined by the server. | [optional] 
**IsCorporate** | **int** | 0&#x3D;individual bank; 1&#x3D;corporate bank. | [optional] 
**ComplianceStatus** | **string** | Compliance review: pending&#x3D;awaiting review; pass&#x3D;approved; reject&#x3D;rejected. | [optional] 
**ChannelStatus** | **string** | Channel review: pending&#x3D;awaiting review; pass&#x3D;approved; reject&#x3D;rejected. | [optional] 
**ChannelPendingReason** | **string** | to_authenticate&#x3D;awaiting authentication; reviewing&#x3D;channel review in progress; null&#x3D;no applicable detail. | [optional] 
**SupplementStatus** | **string** | none&#x3D;not required; to_submit&#x3D;awaiting submission; reviewing&#x3D;under review; reject&#x3D;rejected; pass&#x3D;approved. | [optional] 
**ReviewVersion** | **long** | Latest version of the rejected application for resubmission; do not increment it locally. | [optional] 
**SubmissionVersion** | **int** | Server-side submission round. | [optional] 
**AllowedActions** | **List&lt;string&gt;** | Server-authorized actions: delete&#x3D;delete; view&#x3D;details; supplement&#x3D;supplement; resubmit&#x3D;resubmit rejection; set_default&#x3D;set default; bind_new&#x3D;add a new bank. | [optional] 
**BindingReason** | **string** | Reason for binding a non-same-name bank, at most 500 characters; empty if unavailable. | [optional] 
**WithdrawalRelationship** | **string** | Withdrawal relationship explanation, at most 500 characters; empty if unavailable. | [optional] 
**BankMaterials** | [**OtcBankMaterialViews**](OtcBankMaterialViews.md) |  | [optional] 
**Quota** | [**OtcBankQuota**](OtcBankQuota.md) |  | [optional] 
**OriginalBankId** | **string** | Bank ID as a decimal string. | [optional] 
**ActiveSupplementBankId** | **string** | Bank ID as a decimal string. | [optional] 
**ReplacedByBankId** | **string** | Bank ID as a decimal string. | [optional] 
**ComplianceMemo** | **string** | Compliance review notes. | [optional] 
**ChannelMemo** | **string** | Channel review notes. | [optional] 
**RejectReason** | **string** | Current rejection reason. | [optional] 
**SupplementRejectReason** | **string** | Supplement rejection reason. | [optional] 
**ApprovedAt** | **DateTime?** | Approval time for the current application. UTC. | [optional] 
**FirstApprovedAt** | **DateTime?** | First approval time. UTC. | [optional] 
**CoolingOffExpireAt** | **DateTime?** | Cooling-off deadline; normally 24 hours for same-name and 48 hours for non-same-name new banks, subject to server policy. UTC. | [optional] 
**DeadlineAt** | **DateTime?** | Deadline of an active supplementation campaign; null if not configured. UTC. | [optional] 
**CoolingOffRemainingSeconds** | **int** | Remaining cooling-off seconds. | [optional] 
**CanOrder** | **bool** | Whether bank lifecycle conditions allow orders; other trading admission checks still apply. | [optional] 
**CanDelete** | **bool** | Whether deletion is currently allowed. | [optional] 
**ActivationPending** | **bool** | Whether both reviews passed but quota activation is pending. | [optional] 
**SupplementOverdue** | **bool** | Whether supplementation is overdue. | [optional] 
**ActivationBlockReason** | **string** | BANK_LIMIT_ACTIVE_REACHED&#x3D;concurrent capacity is exhausted; null when not blocked. | [optional] 
**TradeBlockReason** | **string** | BANK_COOLING_OFF&#x3D;cooling-off period; BANK_SUPPLEMENT_EXPIRED&#x3D;overdue supplementation; null when not blocked. | [optional] 
**SupplementSource** | **string** | none&#x3D;none; legacy_rollout&#x3D;historical migration; missing_statement&#x3D;missing bank statement. | [optional] 
**LifecycleRejectReason** | **string** | supplement_expired&#x3D;rejected for overdue supplementation; otherwise null. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)
