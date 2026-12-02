# OrderObjectStorageOpts

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Location** | [**ObjectStorageLocation**](ObjectStorageLocation.md) |  | 
**StorageQuantity** | Pointer to **int32** | Reserved storage capacity in GB, a multiple of 100 between 500 and 1000000. Only for &#x60;reserved&#x60;. | [optional] [default to 500]
**ContractTerm** | Pointer to [**ObjectStorageContractTerm**](ObjectStorageContractTerm.md) |  | [optional] [default to OBJECTSTORAGECONTRACTTERM__1_MONTH]
**DryRun** | Pointer to **bool** | Validates the order and reports whether it would be accepted, without creating a contract. Nothing is ordered and nothing is charged. | [optional] [default to false]

## Methods

### NewOrderObjectStorageOpts

`func NewOrderObjectStorageOpts(location ObjectStorageLocation, ) *OrderObjectStorageOpts`

NewOrderObjectStorageOpts instantiates a new OrderObjectStorageOpts object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOrderObjectStorageOptsWithDefaults

`func NewOrderObjectStorageOptsWithDefaults() *OrderObjectStorageOpts`

NewOrderObjectStorageOptsWithDefaults instantiates a new OrderObjectStorageOpts object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLocation

`func (o *OrderObjectStorageOpts) GetLocation() ObjectStorageLocation`

GetLocation returns the Location field if non-nil, zero value otherwise.

### GetLocationOk

`func (o *OrderObjectStorageOpts) GetLocationOk() (*ObjectStorageLocation, bool)`

GetLocationOk returns a tuple with the Location field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocation

`func (o *OrderObjectStorageOpts) SetLocation(v ObjectStorageLocation)`

SetLocation sets Location field to given value.


### GetStorageQuantity

`func (o *OrderObjectStorageOpts) GetStorageQuantity() int32`

GetStorageQuantity returns the StorageQuantity field if non-nil, zero value otherwise.

### GetStorageQuantityOk

`func (o *OrderObjectStorageOpts) GetStorageQuantityOk() (*int32, bool)`

GetStorageQuantityOk returns a tuple with the StorageQuantity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStorageQuantity

`func (o *OrderObjectStorageOpts) SetStorageQuantity(v int32)`

SetStorageQuantity sets StorageQuantity field to given value.

### HasStorageQuantity

`func (o *OrderObjectStorageOpts) HasStorageQuantity() bool`

HasStorageQuantity returns a boolean if a field has been set.

### GetContractTerm

`func (o *OrderObjectStorageOpts) GetContractTerm() ObjectStorageContractTerm`

GetContractTerm returns the ContractTerm field if non-nil, zero value otherwise.

### GetContractTermOk

`func (o *OrderObjectStorageOpts) GetContractTermOk() (*ObjectStorageContractTerm, bool)`

GetContractTermOk returns a tuple with the ContractTerm field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContractTerm

`func (o *OrderObjectStorageOpts) SetContractTerm(v ObjectStorageContractTerm)`

SetContractTerm sets ContractTerm field to given value.

### HasContractTerm

`func (o *OrderObjectStorageOpts) HasContractTerm() bool`

HasContractTerm returns a boolean if a field has been set.

### GetDryRun

`func (o *OrderObjectStorageOpts) GetDryRun() bool`

GetDryRun returns the DryRun field if non-nil, zero value otherwise.

### GetDryRunOk

`func (o *OrderObjectStorageOpts) GetDryRunOk() (*bool, bool)`

GetDryRunOk returns a tuple with the DryRun field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDryRun

`func (o *OrderObjectStorageOpts) SetDryRun(v bool)`

SetDryRun sets DryRun field to given value.

### HasDryRun

`func (o *OrderObjectStorageOpts) HasDryRun() bool`

HasDryRun returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


