# Hashtables

## Terminology

Term | Definition
----- |-----
**Hashtable** | **a data structure that stores data (key/value pairs) in an associative manner in an array format**
**Hash** | **the result of some algorithm (Hash function) that converts a string into a value or key that represents that string.  Hash values can be used for security, to index and retrieve items in a database, or to index a fixed-size table (array) => Hashtables**
**Buckets** | **what is contained in each index of the array of the hashtable.  Each index is a bucket, buckets are like _Nodes_ for Hastables**
**Collisions** | **the case where multiple keys get hashed to the same location of the hashtable**

## Hashtables Use Cases

**Hash tables are used to do things that require mapping keys to values, with fast access to and retrieval of stored data**  
i.e:   
- Hold unique values
- Dictionaries
- Libraries

## Hashing

- a hash code turns a key into an integer
- hash codes are deterministic => their output is determined only by their input
- Hash codes should never have randomness to them => the same key should always produce the same hash code

## Creating a Hash

- A hashtable is created from an array of appropriate size
- Hashing the data => turn the key/value pairs into numeric values
i.e:
  - Add or multiply all the ASCII values together
  - Multiply it by a prime number
  - Use modulo to get the remainder of the result, when divided by the total size of the array
  - Insert into the array at that index

## Hashtables Internal Methods

### `GetHash()`

accepts a key as a string, conduct the hash, and then return the index of the array where the key/value should be placed

### `Add()`

adding a new key/value pair to a hashtable

- send the key to the GetHash method.
- Once you determine the index of where it should be placed, go to that index
- Check if something exists at that index already, if it doesn’t, add it with the key/value pair.
- If something does exist, add the new key/value pair to the data structure within that bucket.

### `Find()`

takes in a key, gets the Hash, and goes to the index location specified => if the key exists and return the value

### `Contains()`

accepts a key, and return a bool on if that key exists inside the hashtable

