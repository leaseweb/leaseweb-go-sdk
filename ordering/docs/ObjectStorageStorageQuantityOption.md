# ObjectStorageStorageQuantityOption

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Minimum** | Pointer to **int32** | Smallest storage capacity | [optional] 
**Maximum** | Pointer to **int32** | Largest storage capacity | [optional] 
**Step** | Pointer to **int32** | The storage capacity must be a multiple of this value | [optional] 
**Unit** | Pointer to **string** | Unit of the storage capacity | [optional] 

## Methods

### NewObjectStorageStorageQuantityOption

`func NewObjectStorageStorageQuantityOption() *ObjectStorageStorageQuantityOption`

NewObjectStorageStorageQuantityOption instantiates a new ObjectStorageStorageQuantityOption object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewObjectStorageStorageQuantityOptionWithDefaults

`func NewObjectStorageStorageQuantityOptionWithDefaults() *ObjectStorageStorageQuantityOption`

NewObjectStorageStorageQuantityOptionWithDefaults instantiates a new ObjectStorageStorageQuantityOption object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMinimum

`func (o *ObjectStorageStorageQuantityOption) GetMinimum() int32`

GetMinimum returns the Minimum field if non-nil, zero value otherwise.

### GetMinimumOk

`func (o *ObjectStorageStorageQuantityOption) GetMinimumOk() (*int32, bool)`

GetMinimumOk returns a tuple with the Minimum field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinimum

`func (o *ObjectStorageStorageQuantityOption) SetMinimum(v int32)`

SetMinimum sets Minimum field to given value.

### HasMinimum

`func (o *ObjectStorageStorageQuantityOption) HasMinimum() bool`

HasMinimum returns a boolean if a field has been set.

### GetMaximum

`func (o *ObjectStorageStorageQuantityOption) GetMaximum() int32`

GetMaximum returns the Maximum field if non-nil, zero value otherwise.

### GetMaximumOk

`func (o *ObjectStorageStorageQuantityOption) GetMaximumOk() (*int32, bool)`

GetMaximumOk returns a tuple with the Maximum field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaximum

`func (o *ObjectStorageStorageQuantityOption) SetMaximum(v int32)`

SetMaximum sets Maximum field to given value.

### HasMaximum

`func (o *ObjectStorageStorageQuantityOption) HasMaximum() bool`

HasMaximum returns a boolean if a field has been set.

### GetStep

`func (o *ObjectStorageStorageQuantityOption) GetStep() int32`

GetStep returns the Step field if non-nil, zero value otherwise.

### GetStepOk

`func (o *ObjectStorageStorageQuantityOption) GetStepOk() (*int32, bool)`

GetStepOk returns a tuple with the Step field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStep

`func (o *ObjectStorageStorageQuantityOption) SetStep(v int32)`

SetStep sets Step field to given value.

### HasStep

`func (o *ObjectStorageStorageQuantityOption) HasStep() bool`

HasStep returns a boolean if a field has been set.

### GetUnit

`func (o *ObjectStorageStorageQuantityOption) GetUnit() string`

GetUnit returns the Unit field if non-nil, zero value otherwise.

### GetUnitOk

`func (o *ObjectStorageStorageQuantityOption) GetUnitOk() (*string, bool)`

GetUnitOk returns a tuple with the Unit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnit

`func (o *ObjectStorageStorageQuantityOption) SetUnit(v string)`

SetUnit sets Unit field to given value.

### HasUnit

`func (o *ObjectStorageStorageQuantityOption) HasUnit() bool`

HasUnit returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


