This page lists some of the routes available in the Study Cloud API. To see all of the routes, run `php artisan route:list`
# Classes
HTTP Verb | URI | Action | Route Name | Accessed via JS | Permissions
--- | --- | --- | --- | --- | ---
GET | `/classes` | show the class tree page | classes.index | :x: | anyone
GET | `/classes/create` | show the class creation page | classes.create | :x: | anyone signed in
POST | `/classes` | create a new class sent as JSON | classes.store | :heavy_check_mark: | anyone signed in
GET | `/classes/{id}` | show the page for this class | classes.show | :x: | anyone
GET | `/classes/{id}/edit` | show the editor for this class | classes.edit | :x: | anyone signed in
GET | `/data/class?id={id}` | get the JSON representation of this class | classes.json | :heavy_check_mark: | anyone
PATCH (or PUT) | `/classes/{id}` | alter a current class to match the attributes sent as JSON | classes.update | :heavy_check_mark: | anyone signed in
DELETE | `/classes/{id}` | request that this class be deleted | classes.destroy | :heavy_check_mark: | anyone signed in
PATCH | `/classes/attach/{id}` | alter either the parent or children of this class. `id` can be 0 for the root class | classes.attach | :heavy_check_mark: | anyone signed in
GET | `/data/class_tree?id={id}&levels_up={num_levels_up}&levels_down={num_levels_down}&ancestor_resources={false}` | get the ancestors or descendants of a class as JSON | tree.class | :heavy_check_mark: | anyone

### Example JSON sent to `classes.store`
```
{
    "name":"Class 1",
    "parent":2
}
```
where `parent` can be 0 if the root class should be used.

### Example JSON returned by `classes.json`
```
{
    "name":"Class 1",
    "author_name":"Alena Kiehn",
    "status":1,
    "created":"Jan 1, 2019 11:53 PM",
    "updated":"Jan 1, 2019 11:54 PM"
}
```

### Example JSON sent to `classes.update`
```
{
    "name":"Class 1"
}
```

### Example JSON sent to `classes.attach`
```
{
    "parent":2,
    "children":[3, 4, 5]
}
```
where either `parent`, `children`, or both can be provided, and `parent` can be 0 if the root class should be used.

### Example JSON returned by `tree.class`
```
{
    "nodes":[
        {
            "id":"t0",
            "name":"All Classes",
            "author_id":0,
            "status":1,
            "created_at":"2019-01-04 07:30:48",
            "updated_at":"2019-01-04 07:30:48"
        },
        {
            "id":"t2",
            "name":"Class 2",
            "author_id":14,
            "status":1,
            "created_at":"2019-01-04 01:06:59",
            "updated_at":"2019-01-04 01:06:59"
        },
        {
            "id":"r7",
            "name":"Resource 7",
            "author_id":14,
            "created_at":"2019-01-04 01:07:00",
            "updated_at":"2019-01-04 01:07:00"
        },
        {
            "id":"r10",
            "name":"Resource 10",
            "author_id":8,
            "created_at":"2019-01-04 01:07:00",
            "updated_at":"2019-01-04 01:07:00"
        }
    ],
    "connections":[
        {
            "source":"t0",
            "target":"t1"
        },
        {
            "source":"t1",
            "target":"t2"
        },
        {
            "source":"t2",
            "target":"r7"
        },
        {
            "source":"t2",
            "target":"r10"
        }
    ]
}
```

# Topics
HTTP Verb | URI | Action | Route Name | Accessed via JS | Permissions
--- | --- | --- | --- | --- | ---
GET | `/topics` | show the tree | topics.index | :x: | anyone
GET | `/topics/create` | show the topic creation page | topics.create | :x: | anyone signed in
POST | `/topics` | create a new topic sent as JSON | topics.store | :heavy_check_mark: | anyone signed in
GET | `/topics/{id}` | show this topic in the tree | topics.show | :x: | anyone
GET | `/data/topic?id={id}` | get the JSON representation of this topic | topics.json | :heavy_check_mark: | anyone
PATCH (or PUT) | `/topics/{id}` | alter a current topic to match the attributes sent as JSON | topics.update | :heavy_check_mark: | anyone signed in
DELETE | `/topics/{id}` | request that this topic be deleted | topics.destroy | :heavy_check_mark: | anyone signed in
GET | `/data/topic_tree?id={id}&levels_up={num_levels_up}&levels_down={num_levels_down}&ancestor_resources={false}` | get the topic tree as JSON | n/a | :heavy_check_mark: | anyone

### Example JSON sent to `topics.store`
```
{
    "name":"Topic 1"
}
```

### Example JSON returned by `topics.json`
```
{
    "name": "Topic 1",
    "author_name": "Alden Cartwright",
    "created": "Aug 1, 2018 3:08 AM",
    "updated": "Aug 1, 2018 3:08 AM"
}
```

### Example JSON sent to `topics.update`
```
{
    "name":"New Topic 1"
}
```

# Resources
HTTP Verb | URI | Action | Route Name | Accessed via JS | Permissions
--- | --- | --- | --- | --- | ---
GET | `/resources/create` | show the resource creation page | resources.create | :x: | anyone signed in
POST | `/resources` | create a new resource sent as JSON | resources.store | :heavy_check_mark: | anyone signed in
GET | `/resources/{id}` | show the page for this resource | resources.show | :x: | anyone
GET | `/resources/{id}/edit` | show the editor for this resource | resources.edit | :x: | the author of the resource
GET | `/data/resource?id={id}` | get the JSON representation of this resource | resources.json | :heavy_check_mark: | anyone
PATCH (or PUT) | `/resources/{id}` | alter a current resource to match the attributes sent as JSON | resources.update | :heavy_check_mark: | the author of the resource
DELETE | `/resources/{id}` | request that this resource be deleted | resources.destroy | :heavy_check_mark: | the author of the resource
PATCH | `/resources/attach/{id}` | attach this resource to item(s) in the tree | resources.attach | :heavy_check_mark: | the author of the resource
PATCH | `/resources/detach/{id}` | detach this resource from item(s) in the tree | resources.detach | :heavy_check_mark: | the author of the resource

### Example JSON sent to `resources.store`
```
{
    "name":"Resource 2",
    "use_id":1,
    "class_id":1,
    "contents":[
        {
            "name":"Resource Content 2",
            "type":"link",
            "content":"http://www.hessel.com"
        }
    ]
}
```
where `class_id` can be 0 if you want to attach the resource to the root.

### Example JSON returned by `resources.json`
```
{
    "meta":{
        "name":"Resource 2",
        "author_id":13,
        "author_name":"Larissa Ziemann",
        "author_type":"teacher",
        "use_name":"Notes"
    },
    "contents":[
        {
            "id":3,
            "name":"Resource Content 2",
            "type":"link",
            "content":"http://www.hessel.com",
            "created":"Aug 1, 2018 3:08 AM",
            "updated":"Aug 1, 2018 3:08 AM"
        }
    ]
}
```

### Example JSON sent to `resources.update`
```
{
    "id":2,
    "name":"Resource 2",
    "use_id":1,
    "contents":[
        {
            "id":2,
            "name":"Resource Content 2",
            "type":"link",
            "content":"http://www.hessel.com"
        }
    ]
}
```
Besides the `id` attribute, all other attributes of the JSON are optional (including `contents` if it isn't being changed); in other words, you only send the attributes that you'd like changed.

### Example JSON sent to `resources.attach`
```
{
    "topics":[1, 2, 3],
    "class":3
}
```
where either `topics`, `class`, or both can be provided, and `class` cannot be 0. Note that `topics` is disabled for MVP.

### Example JSON sent to `resources.detach`
```
{
    "topics":[1, 2, 3],
    "class":true
}
```
where either `topics`, `class`, or both can be provided, and `class` is a boolean indicating whether this resource should be detached from its class (true detaches and false doesn't do anything). If a resource is not attached to a class, it is considered attached to the root class. Note that `topics` is disabled for MVP.

# Resource Uses
HTTP Verb | URI | Action | Route Name | Accessed via JS | Permissions
--- | --- | --- | --- | --- | ---
GET | `/resource_uses` | get all resource uses as JSON | resource_uses.index | :heavy_check_mark: | anyone
POST | `/resource_uses` | create a new resource use sent as JSON | resource_uses.store | :heavy_check_mark: | anyone signed in
PATCH | `/resource_uses/{id}` | alter a current resource use to match the attributes sent as JSON | resource_uses.update | :heavy_check_mark: | the author of the resource use
DELETE | `/resource_uses/{id}` | delete this resource_use | resource_uses.destroy | :heavy_check_mark: | the author of the resource use
### Example JSON returned by `resource_uses.index`
```
{
    data: [
        {
            "id":1,
            "name":"Class Notes"
        },
        {
            "id":2,
            "name":"Reading Notes"
        },
        {
            "id":3,
            "name":"Flashcards"
        }
    ]
}
```

### Example JSON sent to `resource_uses.store`
```
{
    "name":"Class Notes"
}
```

### Example JSON sent to `resource_uses.update`
```
{
    "name":"New Resource Use Name"
}
```

# Search
HTTP Verb | URI | Action | Route Name | Accessed via JS | Permissions
--- | --- | --- | --- | --- | ---
GET | `/search?q={query}` | show the search page and execute the query if it is specified | search.index | :x: | anyone
GET | `/data/search?q={query}` | get the results of a search query as JSON | search.json | :heavy_check_mark: | anyone

# HTTP Status Codes

### 200

"ok" message: input was correct, code ran

### 504

### 302

Url redirection

### 403

Forbidden, the input is not allowed