# InstallPartition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Mountpoint** | Pointer to **NullableString** | The partition mount point (eg &#x60;/home&#x60;). Mandatory for the root partition (&#x60;/&#x60;) and not intended to be used in swap partition | [optional] 
**Filesystem** | **string** | File system in which partition would be mounted | 
**Size** | **string** | Size of the partition (Normally in MB, but this is OS-specific) | 
**Raid** | Pointer to [**InstallPartitionAllOfRaid**](InstallPartitionAllOfRaid.md) |  | [optional] 

## Methods

### NewInstallPartition

`func NewInstallPartition(filesystem string, size string, ) *InstallPartition`

NewInstallPartition instantiates a new InstallPartition object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInstallPartitionWithDefaults

`func NewInstallPartitionWithDefaults() *InstallPartition`

NewInstallPartitionWithDefaults instantiates a new InstallPartition object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMountpoint

`func (o *InstallPartition) GetMountpoint() string`

GetMountpoint returns the Mountpoint field if non-nil, zero value otherwise.

### GetMountpointOk

`func (o *InstallPartition) GetMountpointOk() (*string, bool)`

GetMountpointOk returns a tuple with the Mountpoint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMountpoint

`func (o *InstallPartition) SetMountpoint(v string)`

SetMountpoint sets Mountpoint field to given value.

### HasMountpoint

`func (o *InstallPartition) HasMountpoint() bool`

HasMountpoint returns a boolean if a field has been set.

### SetMountpointNil

`func (o *InstallPartition) SetMountpointNil(b bool)`

 SetMountpointNil sets the value for Mountpoint to be an explicit nil

### UnsetMountpoint
`func (o *InstallPartition) UnsetMountpoint()`

UnsetMountpoint ensures that no value is present for Mountpoint, not even an explicit nil
### GetFilesystem

`func (o *InstallPartition) GetFilesystem() string`

GetFilesystem returns the Filesystem field if non-nil, zero value otherwise.

### GetFilesystemOk

`func (o *InstallPartition) GetFilesystemOk() (*string, bool)`

GetFilesystemOk returns a tuple with the Filesystem field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilesystem

`func (o *InstallPartition) SetFilesystem(v string)`

SetFilesystem sets Filesystem field to given value.


### GetSize

`func (o *InstallPartition) GetSize() string`

GetSize returns the Size field if non-nil, zero value otherwise.

### GetSizeOk

`func (o *InstallPartition) GetSizeOk() (*string, bool)`

GetSizeOk returns a tuple with the Size field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSize

`func (o *InstallPartition) SetSize(v string)`

SetSize sets Size field to given value.


### GetRaid

`func (o *InstallPartition) GetRaid() InstallPartitionAllOfRaid`

GetRaid returns the Raid field if non-nil, zero value otherwise.

### GetRaidOk

`func (o *InstallPartition) GetRaidOk() (*InstallPartitionAllOfRaid, bool)`

GetRaidOk returns a tuple with the Raid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRaid

`func (o *InstallPartition) SetRaid(v InstallPartitionAllOfRaid)`

SetRaid sets Raid field to given value.

### HasRaid

`func (o *InstallPartition) HasRaid() bool`

HasRaid returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


