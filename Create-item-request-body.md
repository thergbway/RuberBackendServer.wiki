```
----boundary
Content-Disposition: form-data; name="item_info"

{
    !"owner_id"; NEGATIVE INTEGER,
    !"name": STRING FROM 4 TO 100 SYMBOLS INCLUSIVE,
    !"description": STRING FROM 10 SYMBOLS,
    !"category_id": INTEGER,
    !"price": DOUBLE MIN 0.01,
    !"deleted": INTEGER 0 OR 1,
    
    /*NOTE. Crop parameters can be presented together either none of them*/
    "main_photo_crop_x": INTEGER UNKNOWN LIMITS,
    "main_photo_crop_y": INTEGER UNKNOWN LIMITS,
    "main_photo_crop_width": INTEGER MIN 200,
    
    !"has_photo_1": BOOLEAN,
    !"has_photo_2": BOOLEAN,
    !"has_photo_3": BOOLEAN,
    !"has_photo_4": BOOLEAN
}
----boundary
Content-Disposition: form-data; name="main_photo_raw"; filename="some_file_name.jpg"
Content-Type: image/jpeg

FILE_DATA
----boundary
Content-Disposition: form-data; name="photo_1_raw"; filename="some_file_name.jpg"
Content-Type: image/jpeg

FILE_DATA
----boundary
Content-Disposition: form-data; name="photo_2_raw"; filename="some_file_name.jpg"
Content-Type: image/jpeg

FILE_DATA
----boundary
Content-Disposition: form-data; name="photo_3_raw"; filename="some_file_name.jpg"
Content-Type: image/jpeg

FILE_DATA
----boundary
Content-Disposition: form-data; name="photo_4_raw"; filename="some_file_name.jpg"
Content-Type: image/jpeg

FILE_DATA
----boundary
Content-Disposition: form-data; name="main_photo_id"

PHOTO_ID_AS_INTEGER
----boundary
Content-Disposition: form-data; name="photo_1_id"

PHOTO_ID_AS_INTEGER
----boundary
Content-Disposition: form-data; name="photo_2_id"

PHOTO_ID_AS_INTEGER
----boundary
Content-Disposition: form-data; name="photo_3_id"

PHOTO_ID_AS_INTEGER
----boundary
Content-Disposition: form-data; name="photo_4_id"

PHOTO_ID_AS_INTEGER
```