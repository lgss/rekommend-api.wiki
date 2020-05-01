## General

### Home (including styling)
#### Structure
 formatted as follows;
```
{
    "landing": string,
    "title": string,
    "primary": string
}
```
Attribute | Info
--- | ---
landing | The content to be displayed on the home page.
title | The title of the application, used globally
primary | The primary colour (defined as a hex) of the application, used globally

### Positive outcome
#### Structure
 formatted as follows;
```
{
    "content": string,
    "title": string
}
```
Attribute | Info
--- | ---
content | The content to be displayed on the home page.
title | The title of the application, used globally

## Journey

### Structure
An journey is made up of one or more pages and needs to be formatted as follows;
```
{
    "id": string,
    "label": string,
    "parent": string,
    "doc": {
        "pages": [
            {
                "title": string,
                "items": []
            }
        ]
    },
    "type": string,
    "createdAt": string
}
```
Attribute | Info
--- | ---
id    | a unique identity for each journey
label | name of the journey displayed in the player
parent | used to group journeys when displayed in the player
doc   | Attribute holding page array
pages | An array of page objects
title | This will appear at the top of each page
items | An array of item objects that will populate as items on a page
type  | Use to filter the type of 
createdAt | A marker for creation

### Field types
The items array can handle one or more item. In order for a item to display correctly it needs to be added to the items array using one of the following structures;

#### Choice (Multiple & Single)
```
{
    "fieldType": "", // single-choice-input or multiple-choice-input
    "name": string,
    "label": string,
    "choices": [
                   {
                       "value": string,
                       "tags":[]
                   }
    ],
    "includeTags": [],
    "excludeTags": []
}
```
Attribute | Info
--- | ---
fieldType | Signifies the type of field is displayed on the UI
name | A unique name for the item
label | The content of the item that is displayed on the UI
choices | An array of objects that can be selected as a response
value | The content of the response for a given choice that is displayed on the UI
tags | An array of strings for a given choice that will be used to match against resources
includeTags | Used to match against a users response tags. If a match is found the item should be included
excludeTags | Used to match against a users response tags. If a match is found the item should be excluded

#### Single line input
```
{
    "fieldType": "small-text-input",
    "name": string,
    "label": string,
    "placeholder": string
}
```
Attribute | Info
--- | ---
fieldType | Signifies the type of field is displayed on the UI
name | A unique name for the item
label | The content of the item that is displayed on the UI
placeholder | Helpful content that will be rendered inside the response input when a given input is null

## Resource

### Structure
The resources array is filled with resource objects that should be formatted as follow;
```
{
    "name": string,
    "content": string,
    "includeTags": [],
    "excludeTags": []
}
```
Attribute | Info
--- | ---
Name | The name of the resource to be displayed as the resource heading
Content | Information about the resource that will be displayed under the heading
includeTags | Used to match against a users response tags. If a match is found the resource should be included
excludeTags | Used to match against a users response tags. If a match is found the resource should be excluded