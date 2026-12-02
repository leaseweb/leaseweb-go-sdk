# ObjectStoragePrice

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Currency** | Pointer to **string** | Price&#39;s currency | [optional] 
**SetupFee** | Pointer to **float32** | Setup fee | [optional] 
**Total** | Pointer to **float32** | Periodic price for the selected configuration, with the contract term discount applied. Usage is billed on top of it. | [optional] 
**ContractTerm** | Pointer to **string** | Selected contract term | [optional] 
**ContractTerms** | Pointer to [**[]ObjectStorageContractTermItem**](ObjectStorageContractTermItem.md) | Available contract terms | [optional] 
**BillingCycle** | Pointer to **string** | Selected billing cycle | [optional] 
**UsagePrices** | Pointer to [**[]ObjectStorageUsagePrice**](ObjectStorageUsagePrice.md) | Prices per unit of usage, billed on top of the total | [optional] 

## Methods

### NewObjectStoragePrice

`func NewObjectStoragePrice() *ObjectStoragePrice`

NewObjectStoragePrice instantiates a new ObjectStoragePrice object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewObjectStoragePriceWithDefaults

`func NewObjectStoragePriceWithDefaults() *ObjectStoragePrice`

NewObjectStoragePriceWithDefaults instantiates a new ObjectStoragePrice object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCurrency

`func (o *ObjectStoragePrice) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *ObjectStoragePrice) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *ObjectStoragePrice) SetCurrency(v string)`

SetCurrency sets Currency field to given value.

### HasCurrency

`func (o *ObjectStoragePrice) HasCurrency() bool`

HasCurrency returns a boolean if a field has been set.

### GetSetupFee

`func (o *ObjectStoragePrice) GetSetupFee() float32`

GetSetupFee returns the SetupFee field if non-nil, zero value otherwise.

### GetSetupFeeOk

`func (o *ObjectStoragePrice) GetSetupFeeOk() (*float32, bool)`

GetSetupFeeOk returns a tuple with the SetupFee field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSetupFee

`func (o *ObjectStoragePrice) SetSetupFee(v float32)`

SetSetupFee sets SetupFee field to given value.

### HasSetupFee

`func (o *ObjectStoragePrice) HasSetupFee() bool`

HasSetupFee returns a boolean if a field has been set.

### GetTotal

`func (o *ObjectStoragePrice) GetTotal() float32`

GetTotal returns the Total field if non-nil, zero value otherwise.

### GetTotalOk

`func (o *ObjectStoragePrice) GetTotalOk() (*float32, bool)`

GetTotalOk returns a tuple with the Total field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotal

`func (o *ObjectStoragePrice) SetTotal(v float32)`

SetTotal sets Total field to given value.

### HasTotal

`func (o *ObjectStoragePrice) HasTotal() bool`

HasTotal returns a boolean if a field has been set.

### GetContractTerm

`func (o *ObjectStoragePrice) GetContractTerm() string`

GetContractTerm returns the ContractTerm field if non-nil, zero value otherwise.

### GetContractTermOk

`func (o *ObjectStoragePrice) GetContractTermOk() (*string, bool)`

GetContractTermOk returns a tuple with the ContractTerm field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContractTerm

`func (o *ObjectStoragePrice) SetContractTerm(v string)`

SetContractTerm sets ContractTerm field to given value.

### HasContractTerm

`func (o *ObjectStoragePrice) HasContractTerm() bool`

HasContractTerm returns a boolean if a field has been set.

### GetContractTerms

`func (o *ObjectStoragePrice) GetContractTerms() []ObjectStorageContractTermItem`

GetContractTerms returns the ContractTerms field if non-nil, zero value otherwise.

### GetContractTermsOk

`func (o *ObjectStoragePrice) GetContractTermsOk() (*[]ObjectStorageContractTermItem, bool)`

GetContractTermsOk returns a tuple with the ContractTerms field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContractTerms

`func (o *ObjectStoragePrice) SetContractTerms(v []ObjectStorageContractTermItem)`

SetContractTerms sets ContractTerms field to given value.

### HasContractTerms

`func (o *ObjectStoragePrice) HasContractTerms() bool`

HasContractTerms returns a boolean if a field has been set.

### GetBillingCycle

`func (o *ObjectStoragePrice) GetBillingCycle() string`

GetBillingCycle returns the BillingCycle field if non-nil, zero value otherwise.

### GetBillingCycleOk

`func (o *ObjectStoragePrice) GetBillingCycleOk() (*string, bool)`

GetBillingCycleOk returns a tuple with the BillingCycle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBillingCycle

`func (o *ObjectStoragePrice) SetBillingCycle(v string)`

SetBillingCycle sets BillingCycle field to given value.

### HasBillingCycle

`func (o *ObjectStoragePrice) HasBillingCycle() bool`

HasBillingCycle returns a boolean if a field has been set.

### GetUsagePrices

`func (o *ObjectStoragePrice) GetUsagePrices() []ObjectStorageUsagePrice`

GetUsagePrices returns the UsagePrices field if non-nil, zero value otherwise.

### GetUsagePricesOk

`func (o *ObjectStoragePrice) GetUsagePricesOk() (*[]ObjectStorageUsagePrice, bool)`

GetUsagePricesOk returns a tuple with the UsagePrices field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsagePrices

`func (o *ObjectStoragePrice) SetUsagePrices(v []ObjectStorageUsagePrice)`

SetUsagePrices sets UsagePrices field to given value.

### HasUsagePrices

`func (o *ObjectStoragePrice) HasUsagePrices() bool`

HasUsagePrices returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


