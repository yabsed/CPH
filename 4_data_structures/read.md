# Data Structures

## Dynamic Arrays

```c++
vector<int> v; 

v.push_back(3); // [3]
v.push_back(2); // [3,2]
v.push_back(5); // [3,2,5]

cout << v[0] << "\n" // 3
cout << v[1] << "\n" // 2
cout << v[2] << "\n" // 5

for (int i=0; i< v.size(); i++) {
    cout << v[i] << "\n"; 
}
```

The fuction `size` returns the number of elements in the vector. 

A shorter way to iterate through a vector is as follows:

```c++
for (auto x : v){
    cout << x << "\n"; 
}
```

The function `back` returns the last element in the vector. 

The function `pop_back` removes the last element. 

```c++
vector<int> v; 

v.push_back(5); 
v.push_back(2); 

cout<<v.back() << "\n"; // 2

v.pop_back(); 

cout<<v.back() << "\n"; // 5
```

The following code creates a vector with five elements: 

```c++

vector<int> v = {2,4,2,5,1}; 

```

Another way to create a vector is to give the number of elements and the init value for each element: 

```c++
// size 10
vector<int> v(10); 

// size 10, init value 5
vector<int> v(10, 5); 
```

The average time complexity of `push_back` is O(1). 

---

`string` structure is also a dynamicc array that can be used almost like a vector. 

strings can be combined using the `+` symbol. 

`substr(k, x)` returns the substring that begins at position `k` and has length `x`. 

`find(t)` finds the position of the first occurrence of substring `t`

```c++

string a = "hatti"; 

strinb b = a + a; 

cout << b << "\n"; // hattihatti

b[5] = 'v'; 

cout << b << "\n" // hattivatti

string c = b.substr(3, 4); 

cout << c << "\n"; // tiva

```

## Set Structures

basic operations of sets are element insertion, search, and removal. 

`set` struture 

1. maintains the order of the elements
2. provides functions not available in `unordered_set`

`unordered_set` can be more efficient

---

```c++
set<int> s; 

s.insert(3); 
s.insert(2); 
s.insert(5); 

cout << s.count(3) << "\n"; // 1
cout << s.count(4) << "\n"; // 0

s.erase(3); 
s.insert(4); 

cout << s.count(3) << "\n" // 0
cout << s.count(4) << "\n"  // 1
```

it is not possible to access the elements 
using the `[]` notation. 

```c++

set<int> s = {2,5,6,8}; 

cout << s.size() << "\n"; // 4

for (auto x : s) {
    cout << x << "\n"; 
}
```

all their elements are *distinct*. 

`count` returns either 0 or 1. 

```c++
set<int> s; 
s.insert(5); 
s.insert(5); 
s.insert(5); 
cout << s.count(5) << "\n"; // 1
```

---

