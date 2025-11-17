## Attributes

There's some custom attributes implemented into this project you can make use of.

| Attributes       | Description                                                                                                                                     |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| FindObject       | Runs "FindObjectOfType" during PostProcessScene. Field must be Serialized.                                                                      |
| FindParent       | Runs "GetComponent" on the instance's Parent transform during PostProcessScene. Field must be Serialized.                                       |
| FindObjectArray  | Runs "FindObjectsOfType" during PostProcessScene. Field must be an array and Serialized.                                                        |
| FindSiblings     | Runs "GetComponentsInChildren" on the instance's Parent transform during PostProcessScene. Field must be an array and Serialized.               |
| FindChildren     | Runs "GetComponentsInChildren" during PostProcessScene. Field must be an array and Serialized.                                                  |
| SubclassDropdown | Display a dropdown of all non-abstract subclasses of the given field. This must be used in conjunction with the 'SerializeReference' attribute. |
| Vector2Label     | Enforce custom labels for the X and Y values on a Vector2 field.                                                                                |