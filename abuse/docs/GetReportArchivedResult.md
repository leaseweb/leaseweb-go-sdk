# GetReportArchivedResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**StatusCode** | **string** | Always &#x60;ACCEPTED&#x60; when the requested report is archived. | 
**ExceptionMessage** | **string** | A human-readable explanation that the report is being unarchived. | 

## Methods

### NewGetReportArchivedResult

`func NewGetReportArchivedResult(statusCode string, exceptionMessage string, ) *GetReportArchivedResult`

NewGetReportArchivedResult instantiates a new GetReportArchivedResult object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetReportArchivedResultWithDefaults

`func NewGetReportArchivedResultWithDefaults() *GetReportArchivedResult`

NewGetReportArchivedResultWithDefaults instantiates a new GetReportArchivedResult object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStatusCode

`func (o *GetReportArchivedResult) GetStatusCode() string`

GetStatusCode returns the StatusCode field if non-nil, zero value otherwise.

### GetStatusCodeOk

`func (o *GetReportArchivedResult) GetStatusCodeOk() (*string, bool)`

GetStatusCodeOk returns a tuple with the StatusCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusCode

`func (o *GetReportArchivedResult) SetStatusCode(v string)`

SetStatusCode sets StatusCode field to given value.


### GetExceptionMessage

`func (o *GetReportArchivedResult) GetExceptionMessage() string`

GetExceptionMessage returns the ExceptionMessage field if non-nil, zero value otherwise.

### GetExceptionMessageOk

`func (o *GetReportArchivedResult) GetExceptionMessageOk() (*string, bool)`

GetExceptionMessageOk returns a tuple with the ExceptionMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExceptionMessage

`func (o *GetReportArchivedResult) SetExceptionMessage(v string)`

SetExceptionMessage sets ExceptionMessage field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


