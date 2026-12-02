# ObjectStorageUsagePrice

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | Pointer to **string** | What the usage is | [optional] 
**Price** | Pointer to **float32** | Price per unit, with up to 5 decimals | [optional] 
**Currency** | Pointer to **string** | Price&#39;s currency | [optional] 

## Methods

### NewObjectStorageUsagePrice

`func NewObjectStorageUsagePrice() *ObjectStorageUsagePrice`

NewObjectStorageUsagePrice instantiates a new ObjectStorageUsagePrice object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewObjectStorageUsagePriceWithDefaults

`func NewObjectStorageUsagePriceWithDefaults() *ObjectStorageUsagePrice`

NewObjectStorageUsagePriceWithDefaults instantiates a new ObjectStorageUsagePrice object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDescription

`func (o *ObjectStorageUsagePrice) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ObjectStorageUsagePrice) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ObjectStorageUsagePrice) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *ObjectStorageUsagePrice) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetPrice

`func (o *ObjectStorageUsagePrice) GetPrice() float32`

GetPrice returns the Price field if non-nil, zero value otherwise.

### GetPriceOk

`func (o *ObjectStorageUsagePrice) GetPriceOk() (*float32, bool)`

GetPriceOk returns a tuple with the Price field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrice

`func (o *ObjectStorageUsagePrice) SetPrice(v float32)`

SetPrice sets Price field to given value.

### HasPrice

`func (o *ObjectStorageUsagePrice) HasPrice() bool`

HasPrice returns a boolean if a field has been set.

### GetCurrency

`func (o *ObjectStorageUsagePrice) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *ObjectStorageUsagePrice) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *ObjectStorageUsagePrice) SetCurrency(v string)`

SetCurrency sets Currency field to given value.

### HasCurrency

`func (o *ObjectStorageUsagePrice) HasCurrency() bool`

HasCurrency returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


