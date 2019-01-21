MabeEnum\EnumSet
===============

A set of enumerators of the given enumeration (EnumSet&lt;T&gt;)
based on an integer or binary bitset depending of given enumeration size.




* Class name: EnumSet
* Namespace: MabeEnum
* This class implements: Iterator, Countable




Properties
----------


### $enumeration

    private string $enumeration

The classname of the Enumeration



* Visibility: **private**


### $ordinal

    private integer $ordinal

Ordinal number of current iterator position



* Visibility: **private**


### $ordinalMax

    private integer $ordinalMax

Highest possible ordinal number



* Visibility: **private**


### $bitset

    private integer $bitset

Integer or binary (little endian) bitset



* Visibility: **private**


### $fnDoRewind

    private mixed $fnDoRewind = 'doRewindInt'





* Visibility: **private**


### $fnDoCount

    private mixed $fnDoCount = 'doCountInt'





* Visibility: **private**


### $fnDoGetOrdinals

    private mixed $fnDoGetOrdinals = 'doGetOrdinalsInt'





* Visibility: **private**


### $fnDoGetBit

    private mixed $fnDoGetBit = 'doGetBitInt'





* Visibility: **private**


### $fnDoSetBit

    private mixed $fnDoSetBit = 'doSetBitInt'





* Visibility: **private**


### $fnDoUnsetBit

    private mixed $fnDoUnsetBit = 'doUnsetBitInt'





* Visibility: **private**


### $fnDoGetBinaryBitsetLe

    private mixed $fnDoGetBinaryBitsetLe = 'doGetBinaryBitsetLeInt'





* Visibility: **private**


### $fnDoSetBinaryBitsetLe

    private mixed $fnDoSetBinaryBitsetLe = 'doSetBinaryBitsetLeInt'





* Visibility: **private**


Methods
-------


### __construct

    mixed MabeEnum\EnumSet::__construct(string $enumeration)

Constructor



* Visibility: **public**


#### Arguments
* $enumeration **string** - &lt;p&gt;The classname of the enumeration&lt;/p&gt;



### getEnumeration

    string MabeEnum\EnumSet::getEnumeration()

Get the classname of the enumeration



* Visibility: **public**




### attach

    void MabeEnum\EnumSet::attach(\MabeEnum\Enum|null|boolean|integer|float|string|array $enumerator)

Attach a new enumerator or overwrite an existing one



* Visibility: **public**


#### Arguments
* $enumerator **[MabeEnum\Enum](MabeEnum-Enum)|null|boolean|integer|float|string|array**



### detach

    void MabeEnum\EnumSet::detach(\MabeEnum\Enum|null|boolean|integer|float|string|array $enumerator)

Detach the given enumerator



* Visibility: **public**


#### Arguments
* $enumerator **[MabeEnum\Enum](MabeEnum-Enum)|null|boolean|integer|float|string|array**



### contains

    boolean MabeEnum\EnumSet::contains(\MabeEnum\Enum|null|boolean|integer|float|string|array $enumerator)

Test if the given enumerator was attached



* Visibility: **public**


#### Arguments
* $enumerator **[MabeEnum\Enum](MabeEnum-Enum)|null|boolean|integer|float|string|array**



### current

    \MabeEnum\Enum|null MabeEnum\EnumSet::current()

Get the current enumerator



* Visibility: **public**




### key

    integer MabeEnum\EnumSet::key()

Get the ordinal number of the current iterator position



* Visibility: **public**




### next

    void MabeEnum\EnumSet::next()

Go to the next valid iterator position.

If no valid iterator position is found the iterator position will be the last possible + 1.

* Visibility: **public**




### rewind

    void MabeEnum\EnumSet::rewind()

Go to the first valid iterator position.

If no valid iterator position was found the iterator position will be 0.

* Visibility: **public**




### doRewindBin

    void MabeEnum\EnumSet::doRewindBin()

Go to the first valid iterator position.

If no valid iterator position was found the iterator position will be 0.

This is the binary bitset implementation.

* Visibility: **private**




### doRewindInt

    void MabeEnum\EnumSet::doRewindInt()

Go to the first valid iterator position.

If no valid iterator position was found the iterator position will be 0.

This is the binary bitset implementation.

* Visibility: **private**




### valid

    boolean MabeEnum\EnumSet::valid()

Test if the iterator is in a valid state



* Visibility: **public**




### count

    integer MabeEnum\EnumSet::count()

Count the number of elements



* Visibility: **public**




### doCountBin

    integer MabeEnum\EnumSet::doCountBin()

Count the number of elements.

This is the binary bitset implementation.

* Visibility: **private**




### doCountInt

    integer MabeEnum\EnumSet::doCountInt()

Count the number of elements.

This is the integer bitset implementation.

* Visibility: **private**




### isEqual

    boolean MabeEnum\EnumSet::isEqual(\MabeEnum\EnumSet $other)

Check if this EnumSet is the same as other



* Visibility: **public**


#### Arguments
* $other **[MabeEnum\EnumSet](MabeEnum-EnumSet)**



### isSubset

    boolean MabeEnum\EnumSet::isSubset(\MabeEnum\EnumSet $other)

Check if this EnumSet is a subset of other



* Visibility: **public**


#### Arguments
* $other **[MabeEnum\EnumSet](MabeEnum-EnumSet)**



### isSuperset

    boolean MabeEnum\EnumSet::isSuperset(\MabeEnum\EnumSet $other)

Check if this EnumSet is a superset of other



* Visibility: **public**


#### Arguments
* $other **[MabeEnum\EnumSet](MabeEnum-EnumSet)**



### union

    \MabeEnum\EnumSet MabeEnum\EnumSet::union(\MabeEnum\EnumSet $other)

Produce a new set with enumerators from both this and other (this | other)



* Visibility: **public**


#### Arguments
* $other **[MabeEnum\EnumSet](MabeEnum-EnumSet)** - &lt;p&gt;EnumSet of the same enumeration to produce the union&lt;/p&gt;



### intersect

    \MabeEnum\EnumSet MabeEnum\EnumSet::intersect(\MabeEnum\EnumSet $other)

Produce a new set with enumerators common to both this and other (this & other)



* Visibility: **public**


#### Arguments
* $other **[MabeEnum\EnumSet](MabeEnum-EnumSet)** - &lt;p&gt;EnumSet of the same enumeration to produce the intersect&lt;/p&gt;



### diff

    \MabeEnum\EnumSet MabeEnum\EnumSet::diff(\MabeEnum\EnumSet $other)

Produce a new set with enumerators in this but not in other (this - other)



* Visibility: **public**


#### Arguments
* $other **[MabeEnum\EnumSet](MabeEnum-EnumSet)** - &lt;p&gt;EnumSet of the same enumeration to produce the diff&lt;/p&gt;



### symDiff

    \MabeEnum\EnumSet MabeEnum\EnumSet::symDiff(\MabeEnum\EnumSet $other)

Produce a new set with enumerators in either this and other but not in both (this ^ other)



* Visibility: **public**


#### Arguments
* $other **[MabeEnum\EnumSet](MabeEnum-EnumSet)** - &lt;p&gt;EnumSet of the same enumeration to produce the symmetric difference&lt;/p&gt;



### getOrdinals

    array<mixed,integer> MabeEnum\EnumSet::getOrdinals()

Get ordinal numbers of the defined enumerators as array



* Visibility: **public**




### doGetOrdinalsBin

    array<mixed,integer> MabeEnum\EnumSet::doGetOrdinalsBin()

Get ordinal numbers of the defined enumerators as array.

This is the binary bitset implementation.

* Visibility: **private**




### doGetOrdinalsInt

    array<mixed,integer> MabeEnum\EnumSet::doGetOrdinalsInt()

Get ordinal numbers of the defined enumerators as array.

This is the integer bitset implementation.

* Visibility: **private**




### getValues

    array<mixed,null>|array<mixed,boolean>|array<mixed,integer>|array<mixed,float>|array<mixed,string> MabeEnum\EnumSet::getValues()

Get values of the defined enumerators as array



* Visibility: **public**




### getNames

    array<mixed,string> MabeEnum\EnumSet::getNames()

Get names of the defined enumerators as array



* Visibility: **public**




### getEnumerators

    array<mixed,\MabeEnum\Enum> MabeEnum\EnumSet::getEnumerators()

Get the defined enumerators as array



* Visibility: **public**




### getBinaryBitsetLe

    string MabeEnum\EnumSet::getBinaryBitsetLe()

Get binary bitset in little-endian order



* Visibility: **public**




### doGetBinaryBitsetLeBin

    string MabeEnum\EnumSet::doGetBinaryBitsetLeBin()

Get binary bitset in little-endian order.

This is the binary bitset implementation.

* Visibility: **private**




### doGetBinaryBitsetLeInt

    string MabeEnum\EnumSet::doGetBinaryBitsetLeInt()

Get binary bitset in little-endian order.

This is the integer bitset implementation.

* Visibility: **private**




### setBinaryBitsetLe

    void MabeEnum\EnumSet::setBinaryBitsetLe(string $bitset)

Set binary bitset in little-endian order

NOTE: It resets the current position of the iterator

* Visibility: **public**


#### Arguments
* $bitset **string**



### doSetBinaryBitsetLeBin

    void MabeEnum\EnumSet::doSetBinaryBitsetLeBin(string $bitset)

Set binary bitset in little-endian order

NOTE: It resets the current position of the iterator

* Visibility: **private**


#### Arguments
* $bitset **string**



### doSetBinaryBitsetLeInt

    void MabeEnum\EnumSet::doSetBinaryBitsetLeInt(string $bitset)

Set binary bitset in little-endian order

NOTE: It resets the current position of the iterator

* Visibility: **private**


#### Arguments
* $bitset **string**



### getBinaryBitsetBe

    string MabeEnum\EnumSet::getBinaryBitsetBe()

Get binary bitset in big-endian order



* Visibility: **public**




### setBinaryBitsetBe

    void MabeEnum\EnumSet::setBinaryBitsetBe(string $bitset)

Set binary bitset in big-endian order

NOTE: It resets the current position of the iterator

* Visibility: **public**


#### Arguments
* $bitset **string**



### getBit

    boolean MabeEnum\EnumSet::getBit(integer $ordinal)

Get a bit at the given ordinal number



* Visibility: **public**


#### Arguments
* $ordinal **integer** - &lt;p&gt;Ordinal number of bit to get&lt;/p&gt;



### doGetBitBin

    boolean MabeEnum\EnumSet::doGetBitBin(integer $ordinal)

Get a bit at the given ordinal number.

This is the binary bitset implementation.

* Visibility: **private**


#### Arguments
* $ordinal **integer** - &lt;p&gt;Ordinal number of bit to get&lt;/p&gt;



### doGetBitInt

    boolean MabeEnum\EnumSet::doGetBitInt(integer $ordinal)

Get a bit at the given ordinal number.

This is the integer bitset implementation.

* Visibility: **private**


#### Arguments
* $ordinal **integer** - &lt;p&gt;Ordinal number of bit to get&lt;/p&gt;



### setBit

    void MabeEnum\EnumSet::setBit(integer $ordinal, boolean $bit)

Set a bit at the given ordinal number



* Visibility: **public**


#### Arguments
* $ordinal **integer** - &lt;p&gt;Ordnal number of bit to set&lt;/p&gt;
* $bit **boolean** - &lt;p&gt;The bit to set&lt;/p&gt;



### doSetBitBin

    void MabeEnum\EnumSet::doSetBitBin(integer $ordinal)

Set a bit at the given ordinal number.

This is the binary bitset implementation.

* Visibility: **private**


#### Arguments
* $ordinal **integer** - &lt;p&gt;Ordnal number of bit to set&lt;/p&gt;



### doSetBitInt

    void MabeEnum\EnumSet::doSetBitInt(integer $ordinal)

Set a bit at the given ordinal number.

This is the binary bitset implementation.

* Visibility: **private**


#### Arguments
* $ordinal **integer** - &lt;p&gt;Ordnal number of bit to set&lt;/p&gt;



### doUnsetBitBin

    void MabeEnum\EnumSet::doUnsetBitBin(integer $ordinal)

Unset a bit at the given ordinal number.

This is the binary bitset implementation.

* Visibility: **private**


#### Arguments
* $ordinal **integer** - &lt;p&gt;Ordinal number of bit to unset&lt;/p&gt;



### doUnsetBitInt

    void MabeEnum\EnumSet::doUnsetBitInt(integer $ordinal)

Unset a bit at the given ordinal number.

This is the integer bitset implementation.

* Visibility: **private**


#### Arguments
* $ordinal **integer** - &lt;p&gt;Ordinal number of bit to unset&lt;/p&gt;


