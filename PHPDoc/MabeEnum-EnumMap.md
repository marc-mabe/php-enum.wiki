MabeEnum\EnumMap
===============

EnumMap implementation in base of SplObjectStorage




* Class name: EnumMap
* Namespace: MabeEnum
* Parent class: SplObjectStorage



Constants
----------


### KEY_AS_INDEX

    const KEY_AS_INDEX = 1





### KEY_AS_NAME

    const KEY_AS_NAME = 2





### KEY_AS_VALUE

    const KEY_AS_VALUE = 3





### KEY_AS_ORDINAL

    const KEY_AS_ORDINAL = 4





### CURRENT_AS_ENUM

    const CURRENT_AS_ENUM = 8





### CURRENT_AS_DATA

    const CURRENT_AS_DATA = 16





### CURRENT_AS_NAME

    const CURRENT_AS_NAME = 24





### CURRENT_AS_VALUE

    const CURRENT_AS_VALUE = 32





### CURRENT_AS_ORDINAL

    const CURRENT_AS_ORDINAL = 40





Properties
----------


### $enumeration

    private string $enumeration

The classname of the enumeration type



* Visibility: **private**


### $flags

    private integer $flags = 9

Flags to define behaviors
(Default = KEY_AS_INDEX | CURRENT_AS_ENUM)



* Visibility: **private**


Methods
-------


### __construct

    mixed MabeEnum\EnumMap::__construct(string $enumeration, integer|null $flags)

Constructor



* Visibility: **public**


#### Arguments
* $enumeration **string** - &lt;p&gt;The classname of the enumeration type&lt;/p&gt;
* $flags **integer|null** - &lt;p&gt;Behaviour flags, see KEY&lt;em&gt;AS&lt;/em&gt;&lt;em&gt; and CURRENT&lt;em&gt;AS&lt;/em&gt;&lt;/em&gt; constants&lt;/p&gt;



### getEnumClass

    string MabeEnum\EnumMap::getEnumClass()

Get the classname of the enumeration



* Visibility: **public**




### getEnumeration

    string MabeEnum\EnumMap::getEnumeration()

Get the classname of the enumeration



* Visibility: **public**




### setFlags

    void MabeEnum\EnumMap::setFlags(integer $flags)

Set behaviour flags
see KEY_AS_* and CURRENT_AS_* constants



* Visibility: **public**


#### Arguments
* $flags **integer**



### getFlags

    integer MabeEnum\EnumMap::getFlags()

Get the behaviour flags



* Visibility: **public**




### attach

    void MabeEnum\EnumMap::attach(\MabeEnum\Enum|null|boolean|integer|float|string $enumerator, mixed $data)

Attach a new enumerator or overwrite an existing one



* Visibility: **public**


#### Arguments
* $enumerator **[MabeEnum\Enum](MabeEnum-Enum.md)|null|boolean|integer|float|string**
* $data **mixed**



### contains

    boolean MabeEnum\EnumMap::contains(\MabeEnum\Enum|null|boolean|integer|float|string $enumerator)

Test if the given enumerator exists



* Visibility: **public**


#### Arguments
* $enumerator **[MabeEnum\Enum](MabeEnum-Enum.md)|null|boolean|integer|float|string**



### detach

    void MabeEnum\EnumMap::detach(\MabeEnum\Enum|null|boolean|integer|float|string $enumerator)

Detach an enumerator



* Visibility: **public**


#### Arguments
* $enumerator **[MabeEnum\Enum](MabeEnum-Enum.md)|null|boolean|integer|float|string**



### getHash

    string MabeEnum\EnumMap::getHash(\MabeEnum\Enum|scalar $enumerator)

Get a unique identifier for the given enumerator



* Visibility: **public**


#### Arguments
* $enumerator **[MabeEnum\Enum](MabeEnum-Enum.md)|scalar**



### offsetExists

    boolean MabeEnum\EnumMap::offsetExists(\MabeEnum\Enum|null|boolean|integer|float|string $enumerator)

Test if the given enumerator exists



* Visibility: **public**


#### Arguments
* $enumerator **[MabeEnum\Enum](MabeEnum-Enum.md)|null|boolean|integer|float|string**



### offsetGet

    mixed MabeEnum\EnumMap::offsetGet(\MabeEnum\Enum|null|boolean|integer|float|string $enumerator)

Get mapped data for the given enumerator



* Visibility: **public**


#### Arguments
* $enumerator **[MabeEnum\Enum](MabeEnum-Enum.md)|null|boolean|integer|float|string**



### offsetSet

    void MabeEnum\EnumMap::offsetSet(\MabeEnum\Enum|null|boolean|integer|float|string $enumerator, mixed $data)

Attach a new enumerator or overwrite an existing one



* Visibility: **public**


#### Arguments
* $enumerator **[MabeEnum\Enum](MabeEnum-Enum.md)|null|boolean|integer|float|string**
* $data **mixed**



### offsetUnset

    void MabeEnum\EnumMap::offsetUnset(\MabeEnum\Enum|null|boolean|integer|float|string $enumerator)

Detach an existing enumerator



* Visibility: **public**


#### Arguments
* $enumerator **[MabeEnum\Enum](MabeEnum-Enum.md)|null|boolean|integer|float|string**



### current

    mixed MabeEnum\EnumMap::current()

Get the current item
The return value varied by the behaviour of the current flag



* Visibility: **public**




### key

    null|boolean|integer|float|string MabeEnum\EnumMap::key()

Get the current item-key
The return value varied by the behaviour of the key flag



* Visibility: **public**



