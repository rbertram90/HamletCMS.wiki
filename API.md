The API is in early stages of development and is likely to change - intention is for use with blog widgets so everyone can create them, without need for in-depth knowledge of the code base.

All responses are in JSON format.

# Blogs
## GET /api/blogs
Get information on blog by ID

### Parameters
**blog_id** required

### Example Response

    {
        "id": "1083824098",
        "name": "My wonderful blog",
        "description": "Documenting things that happen",
        "user_id": "126",
        "anon_search": "1",
        "visibility": "anon",
        "widgetJSON": "...",
        "pagelist": "t:sports,t:games,204",
        "category": "general"
    }

## GET /api/blogs/count
Count the number of blogs in database

### Example response
    32

## GET /api/blogs/count/byLetter
Get an array with 27 elements, each key is the first letter (26 letters + '0' = anything that's not a letter) and each value is the count of blogs that exist in the database beginning with that letter. This function was a specific requirement for a front-page widget.

### Example Response
    {
        "0": 1,
        "A": 0,
        "B": 4,
        "C": 0,
        "D": 1,
        "E": 0,
        "F": 3,
        "G": 0,
        "H": 2,
        "I": 0,
        "J": 1,
        "K": 0,
        "L": 2,
        "M": 1,
        "N": 0,
        "O": 1,
        "P": 0,
        "Q": 0,
        "R": 2,
        "S": 2,
        "T": 0,
        "U": 0,
        "V": 0,
        "W": 1,
        "X": 0,
        "Y": 0,
        "Z": 0
    }

