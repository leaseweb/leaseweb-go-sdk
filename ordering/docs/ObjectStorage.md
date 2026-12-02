# ObjectStorage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | Id of the Object Storage product | [optional] 
**Name** | Pointer to **string** | Name of the Object Storage product | [optional] 
**Description** | Pointer to **string** | Description of the Object Storage product | [optional] 
**Location** | Pointer to **[]string** | All locations where the Object Storage product is available, regardless of the API key&#39;s entity | [optional] 
**StorageQuantity** | Pointer to **int32** | Selected storage capacity in GB. Only for &#x60;reserved&#x60;. | [optional] 
**ConfigurationOptions** | Pointer to [**ObjectStorageConfigurationOptions**](ObjectStorageConfigurationOptions.md) |  | [optional] 
**Price** | Pointer to [**ObjectStoragePrice**](ObjectStoragePrice.md) |  | [optional] 

## Methods

### NewObjectStorage

`func NewObjectStorage() *ObjectStorage`

NewObjectStorage instantiates a new ObjectStorage object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewObjectStorageWithDefaults

`func NewObjectStorageWithDefaults() *ObjectStorage`

NewObjectStorageWithDefaults instantiates a new ObjectStorage object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ObjectStorage) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ObjectStorage) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ObjectStorage) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *ObjectStorage) HasId() bool`

HasId returns a boolean if a field has been set.

### GetName

`func (o *ObjectStorage) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ObjectStorage) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ObjectStorage) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *ObjectStorage) HasName() bool`

HasName returns a boolean if a field has been set.

### GetDescription

`func (o *ObjectStorage) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ObjectStorage) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ObjectStorage) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *ObjectStorage) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetLocation

`func (o *ObjectStorage) GetLocation() []string`

GetLocation returns the Location field if non-nil, zero value otherwise.

### GetLocationOk

`func (o *ObjectStorage) GetLocationOk() (*[]string, bool)`

GetLocationOk returns a tuple with the Location field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocation

`func (o *ObjectStorage) SetLocation(v []string)`

SetLocation sets Location field to given value.

### HasLocation

`func (o *ObjectStorage) HasLocation() bool`

HasLocation returns a boolean if a field has been set.

### GetStorageQuantity

`func (o *ObjectStorage) GetStorageQuantity() int32`

GetStorageQuantity returns the StorageQuantity field if non-nil, zero value otherwise.

### GetStorageQuantityOk

`func (o *ObjectStorage) GetStorageQuantityOk() (*int32, bool)`

GetStorageQuantityOk returns a tuple with the StorageQuantity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStorageQuantity

`func (o *ObjectStorage) SetStorageQuantity(v int32)`

SetStorageQuantity sets StorageQuantity field to given value.

### HasStorageQuantity

`func (o *ObjectStorage) HasStorageQuantity() bool`

HasStorageQuantity returns a boolean if a field has been set.

### GetConfigurationOptions

`func (o *ObjectStorage) GetConfigurationOptions() ObjectStorageConfigurationOptions`

GetConfigurationOptions returns the ConfigurationOptions field if non-nil, zero value otherwise.

### GetConfigurationOptionsOk

`func (o *ObjectStorage) GetConfigurationOptionsOk() (*ObjectStorageConfigurationOptions, bool)`

GetConfigurationOptionsOk returns a tuple with the ConfigurationOptions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfigurationOptions

`func (o *ObjectStorage) SetConfigurationOptions(v ObjectStorageConfigurationOptions)`

SetConfigurationOptions sets ConfigurationOptions field to given value.

### HasConfigurationOptions

`func (o *ObjectStorage) HasConfigurationOptions() bool`

HasConfigurationOptions returns a boolean if a field has been set.

### GetPrice

`func (o *ObjectStorage) GetPrice() ObjectStoragePrice`

GetPrice returns the Price field if non-nil, zero value otherwise.

### GetPriceOk

`func (o *ObjectStorage) GetPriceOk() (*ObjectStoragePrice, bool)`

GetPriceOk returns a tuple with the Price field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrice

`func (o *ObjectStorage) SetPrice(v ObjectStoragePrice)`

SetPrice sets Price field to given value.

### HasPrice

`func (o *ObjectStorage) HasPrice() bool`

HasPrice returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


