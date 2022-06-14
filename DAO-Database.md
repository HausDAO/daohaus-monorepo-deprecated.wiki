## v3

### Overview

Specification for a riduclously simple DAO managed database utilizing Poster contracts and the daohaus v3 subgraph. 

### Features

**1. Enable DAOs to own metadata**
- stored in contract events and the daohaus subgraph and esily queried with other dao data
- only updated by DAO members
    - validations levels: loot holder, share holder, ratified by proposal

**2. Flexible and extendbale db tables and fields**
- this spec will define the schema for basic DAO profile metadata

**3. Store a history of data updates**

### Specifcation

#### Writing data

Writing DAO data will be done through the post function in the poster contract on that DAOs network. Poster has been deployed at `0x000000000000cd17345801aa8147b8D3950260FF` on most networks.


```solidity
contract Poster {

    event NewPost(address indexed user, string content, string indexed tag);

    function post(string calldata content, string calldata tag) public {
        emit NewPost(msg.sender, content, tag);
    }
}
```

#### post function arguments

##### string calldata content
Json string with relevant key/values for the type of record.

DAO profile record:
```json=
{
    "dao": "0x0",
    "name": "kovan cco v2",
    "description": "tester",
    "longDescription": "some long description",
    "purpose": "Products",
    "avatarImg": "QmWLh8vCksEhmPQsyS6BgXtytkBAmtoJ68qpiTuJx47u22"
    "links": {
        "website": "",
        "twitter": "",
        "discord": "https://discord.gg/V4M4h5EX",
        "telegram": "",
        "medium": "",
        "other": ""
    },
    "tags": ['some', 'tags'],
}
```
- 'dao' is a required field on all posts and will be used for lookup in the subgraph mappings
- all fields will be intrpreted as strings unless indicated
- avatarImg should be a ipfs hash
- links will be a json string of link key/value pairs

**TODO: discuss including content type in fields**
- types could include string, ipfs, markdown, nested json
- downside is it adds more overhead
```json=
{
    "name": {
        content: '0x0',
        contentType: 'string'
    },
    "avatarImg": {
        content: "QmWLh8vCksEhmPQsyS6BgXtytkBAmtoJ68qpiTuJx47u22",
        contentType: 'ipfs'
    }
}
```

##### string calldata tag
String with dot notation that will aid subgraph indexing and parsing. These are emited as indexed params so they are not human readible in events and subgraph mappings.

Format: `<app: daohaus>.<pemission level>.<target table>`

Permission levels:
```
- member: share or loot holder
- shares: share holder
- loot: loot holder
- proposal: post must be done in the execution action of a passed proposal 
```

We will only have one target table at alpha stage used for DAO profile.

DAO profile record tag: `daohaus.shares.daoProfile`


#### Indexing data

The daohaus v3 subgraph will subscribe the the `NewPost` event and map valid data into Record entities.



```gql
type Record @entity {
  id: ID!
  createdAt: String!
  createdBy: Bytes!
  dao: Dao!
  tag: Bytes!
  table: String!
  contentType: String!
  content: String!
}
```
- 
- content type will always be json for these alpha records, but adding for future flexibility


##### validation
- only defined tags will be indexed
- permission level validationperformed in the mapping based on permission level in tag
    - mapping will lookup share/loot holders or ensure the msg.sender is the daos safe address
- validate content string is json and has a dao property with a valid dao address

##### mapping
- ID: block timestamp + log index
- createdAt: block timestamp
- createdBy: msg.sender (event.params.address)
- dao: dao address (parsed from json and validated)
- tag: event.params.tag
- table: String (derived form tag)
- contentType:will always be json for these alpha records, but adding for future flexibility)
- content: json from post - event.params.content


### Reading data
Record entities can be looked up by dao address + table. Sorting by the createdAt field, descending will return the most recent snapshot of the table's data.

example:

```.gql
{
    records(
        where: {dao: '0x0', table: 'daoProfile'}
        first: 1
        orderBy: createdAt
        orderDirection: desc
      ) 
     {id, content, table}
 }

```

**TODO: discuss adding a entity per table type to store the most recent data snapshot in additon to the historical record history**
- ie) single DaoProfile entity updated each time a new record comes in
- might eliminate confusion for clients not aware of how to query for the latest data

### Reference

[Poster Constract Spec](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-3722.md)

[Notes and v2 thoughts](https://hackmd.io/Z9X2yRlhSbaurnP5FVA-LQ)