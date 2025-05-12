# CodeContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**language** | **str** |  | 
**code** | **str** |  | 

## Example

```python
from blockcontent.models.code_content import CodeContent

# TODO update the JSON string below
json = "{}"
# create an instance of CodeContent from a JSON string
code_content_instance = CodeContent.from_json(json)
# print the JSON string representation of the object
print(CodeContent.to_json())

# convert the object into a dict
code_content_dict = code_content_instance.to_dict()
# create an instance of CodeContent from a dict
code_content_from_dict = CodeContent.from_dict(code_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


