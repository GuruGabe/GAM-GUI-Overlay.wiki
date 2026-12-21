Buildings, room equipment and the rooms people can book in Calendar.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

**Buildings**

- [List buildings](#list-buildings)
- [Building info](#building-info)
- [Create building](#create-building)
- [Update a building](#update-a-building)
- [Delete building (DESTRUCTIVE)](#delete-building-destructive)

**Rooms &amp; resources**

- [List calendar resources (rooms)](#list-calendar-resources-rooms)
- [Room / resource info](#room--resource-info)
- [Create calendar resource (room)](#create-calendar-resource-room)
- [Update a room / resource](#update-a-room--resource)
- [Delete calendar resource (DESTRUCTIVE)](#delete-calendar-resource-destructive)

**Room features**

- [List features](#list-features)
- [Create feature](#create-feature)
- [Rename a feature](#rename-a-feature)
- [Delete a feature (DESTRUCTIVE)](#delete-a-feature-destructive)

---

## Buildings

### List buildings

Prints the buildings defined for resource booking.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print buildings [todrive]
```

### Building info

Shows a building's details (address, floors, and so on).

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Building ID | Yes | *Pick...* lists them. |

```
gam info building <Building ID>
```

### Create building

Creates a building. Add floors/address in the advanced box, e.g. floors '1,2,3'.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Building name | Yes |  |

```
gam create building <Building name>
```

### Update a building

Changes a building's details. Put the changes in the box, e.g. name "Main Office" floors 1,2,3 address "123 Main St" city Austin

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Building ID | Yes | *Pick...* lists them. |
| Changes (required, see example) | Yes |  |

```
gam update building <Building ID>
```

### Delete building (DESTRUCTIVE)

Deletes a building by its ID. Undo: none in GAM - create it again if needed.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Building ID | Yes | *Pick...* lists them. |

```
gam delete building <Building ID>
```

## Rooms &amp; resources

### List calendar resources (rooms)

Prints bookable resources such as rooms and equipment.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print resources [todrive]
```

### Room / resource info

Shows a bookable room or resource. Add acls in the advanced box to see who can book it.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Resource ID | Yes | *Pick...* lists them. |

```
gam info resource <Resource ID>
```

### Create calendar resource (room)

Creates a bookable resource. Add type/capacity/building in the advanced box, e.g. capacity 30 buildingid Main type Room.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Resource ID (short unique code) | Yes |  |
| Display name | Yes |  |

```
gam create resource <Resource ID> <Display name>
```

### Update a room / resource

Changes a bookable room or resource. Put the changes in the box, e.g. name "Room 101" capacity 30 buildingid &lt;ID&gt; floor 1 addfeatures Projector

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Resource ID | Yes | *Pick...* lists them. |
| Changes (required, see example) | Yes |  |

```
gam update resource <Resource ID>
```

### Delete calendar resource (DESTRUCTIVE)

Deletes a bookable resource by ID. Undo: none in GAM - create it again if needed.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Resource ID | Yes | *Pick...* lists them. |

```
gam delete resource <Resource ID>
```

## Room features

### List features

Prints room features (e.g. Projector, Whiteboard).

Only reads - Results to screen, Google Sheet or CSV.

```
gam print features [todrive]
```

### Create feature

Creates a room feature that resources can advertise.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Feature name | Yes |  |

```
gam create feature name <Feature name>
```

### Rename a feature

Renames a room feature (e.g. 'Projector' to 'Projector - HDMI').

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Current feature name | Yes |  |
| New name | Yes |  |

```
gam update feature <Current feature name> name <New name>
```

### Delete a feature (DESTRUCTIVE)

Deletes a room feature. Remove it from rooms first. Undo: none in GAM - create it again if needed.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Feature name | Yes |  |

```
gam delete feature <Feature name>
```
