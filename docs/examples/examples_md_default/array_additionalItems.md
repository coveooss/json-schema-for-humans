# Schema Docs

- [1. Property `root > address`](#address)
  - [1.1. root > address > a number](#address_items_i0)
  - [1.2. root > address > address item 1](#address_items_i1)
  - [1.3. root > address > again a string](#address_items_i2)
  - [1.4. root > address > finally an enum](#address_items_i3)
- [2. Property `root > addressLines`](#addressLines)
  - [2.1. root > addressLines > addressLines item 0](#addressLines_items_i0)
- [3. Property `root > arrayEmpty`](#arrayEmpty)

|                           |                  |
| ------------------------- | ---------------- |
| **Type**                  | `object`         |
| **Required**              | No               |
| **Additional properties** | Any type allowed |

**Description:** A little food fun

| Property                         | Pattern | Type  | Deprecated | Definition | Title/Description                                        |
| -------------------------------- | ------- | ----- | ---------- | ---------- | -------------------------------------------------------- |
| - [address](#address )           | No      | array | No         | -          | -                                                        |
| - [addressLines](#addressLines ) | No      | array | No         | -          | list of address lines                                    |
| - [arrayEmpty](#arrayEmpty )     | No      | array | No         | -          | This is not a valid JSON Schema, but let's do it anyway. |

## <a name="address"></a>1. Property `root > address`

|              |         |
| ------------ | ------- |
| **Type**     | `array` |
| **Required** | No      |

**Example:**

```json
[
    1600,
    "Pennsylvania",
    "Avenue",
    "NW",
    "Washington"
]
```

|                      | Array restrictions |
| -------------------- | ------------------ |
| **Min items**        | N/A                |
| **Max items**        | N/A                |
| **Items unicity**    | False              |
| **Additional items** | True               |
| **Tuple validation** | See below          |

| Each item of this array must be      | Description          |
| ------------------------------------ | -------------------- |
| [a number](#address_items_i0)        | -                    |
| [address item 1](#address_items_i1)  | followed by a string |
| [again a string](#address_items_i2)  | -                    |
| [finally an enum](#address_items_i3) | -                    |

### <a name="address_items_i0"></a>1.1. root > address > a number

**Title:** a number

|              |          |
| ------------ | -------- |
| **Type**     | `number` |
| **Required** | No       |

### <a name="address_items_i1"></a>1.2. root > address > address item 1

|              |          |
| ------------ | -------- |
| **Type**     | `string` |
| **Required** | No       |

**Description:** followed by a string

### <a name="address_items_i2"></a>1.3. root > address > again a string

**Title:** again a string

|              |                    |
| ------------ | ------------------ |
| **Type**     | `enum (of string)` |
| **Required** | No                 |

Must be one of:
* "Street"
* "Avenue"
* "Boulevard"

### <a name="address_items_i3"></a>1.4. root > address > finally an enum

**Title:** finally an enum

|              |                    |
| ------------ | ------------------ |
| **Type**     | `enum (of string)` |
| **Required** | No                 |

Must be one of:
* "NW"
* "NE"
* "SW"
* "SE"

## <a name="addressLines"></a>2. Property `root > addressLines`

|              |         |
| ------------ | ------- |
| **Type**     | `array` |
| **Required** | No      |

**Description:** list of address lines

|                      | Array restrictions |
| -------------------- | ------------------ |
| **Min items**        | N/A                |
| **Max items**        | N/A                |
| **Items unicity**    | False              |
| **Additional items** | False              |
| **Tuple validation** | See below          |

| Each item of this array must be               | Description |
| --------------------------------------------- | ----------- |
| [addressLines item 0](#addressLines_items_i0) | -           |

### <a name="addressLines_items_i0"></a>2.1. root > addressLines > addressLines item 0

|              |          |
| ------------ | -------- |
| **Type**     | `string` |
| **Required** | No       |

## <a name="arrayEmpty"></a>3. Property `root > arrayEmpty`

|              |         |
| ------------ | ------- |
| **Type**     | `array` |
| **Required** | No      |

**Description:** This is not a valid JSON Schema, but let's do it anyway.

|                      | Array restrictions |
| -------------------- | ------------------ |
| **Min items**        | N/A                |
| **Max items**        | N/A                |
| **Items unicity**    | False              |
| **Additional items** | False              |
| **Tuple validation** | N/A                |

----------------------------------------------------------------------------------------------------------------------------
Generated using [json-schema-for-humans](https://github.com/coveooss/json-schema-for-humans)
