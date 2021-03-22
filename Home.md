# Welcome to the Installing-mongocxx-on-windows

## Prerequisites

* cmake-3.19.7-win32x86 <br/><br/>
  > You can download it from https://cmake.org/download/
* Visual Studio 19 Community Edition with MSVC v142 <br/><br/>
   Make sure that your visual studio is configured for c\c++ development.<br/>
   If the visual studio is not configured for  c\c++ you need to modify it from visual studio installer >refer to this : https://ibb.co/WBqzHqD <br/>
<br/>


* Boost 1_75_0  
        Download and extarct into  boost into C:\local\boost_1_75_0 <br/>
        Download link : https://www.boost.org/  <br/><br/>
* CLion IDE

## step 1 : Install mongoc <br/>
   Clone the mongoc from github <br/>
    
         $ git clone https://github.com/mongodb/mongo-c-driver.git
         $ cd mongo-c-driver 
         $ git checkout 1.17.4  # To build a particular release 
         $ python build/calc_release_version.py > VERSION_CURRENT 
         $ mkdir cmake-build 
         $ cd cmake-build 

 Prepare the build with Visual Studios <br/>
 
 `  cmake -G "Visual Studio 16 2019" -A Win32 
       -DCMAKE_INSTALL_PREFIX="C:\mongo-c-driver" 
       -DCMAKE_PREFIX_PATH="C:\mongo-c-driver" 
       ..`
<br/><br/>
Build using CMake<br/><br/>
`cmake --build . --config RelWithDebInfo` <br/>
Install <br/>
 `cmake --build . --config RelWithDebInfo --target install`


## step 2 : Install mongo-cxx 
Download and extract the mongo-cxx driver <br/>

   ```
   curl -OL https://github.com/mongodb/mongo-cxx-driver/releases/download/r3.6.2/mongo-cxx-driver-r3.6.2.tar.gz 
   tar -xzf mongo-cxx-driver-r3.6.2.tar.gz 
   cd mongo-cxx-driver-r3.6.2/build 
   ```
<br/><br/>
Configure the driver
 ```
    cmake -G "Visual Studio 14 2015 Win64" -DBOOST_ROOT="C:\local\boost_1_75_0"  -DCMAKE_PREFIX_PATH="C:\mongo-c-driver"
    -DCMAKE_INSTALL_PREFIX="C:\mongo-cxx-driver" ..

 ```
Build and install it
```
cmake --build .
cmake --build . --target install
```
## Step 3 : Configure CLion Environment 
 We need to use same compiler that we used to install the driver for compile our program as well . So that we need to change CLion settings to use MSVC as it's compiler <br/>
 File --> Settings --> Build,Execution,Deployment --> Toolchains <br/> Make sure to set architecture as x86 <br/> 
 Reffer to this image to change CLion settings : https://ibb.co/92Pjy79

## Step 4 : CMakeList
Create a new project in CLion and edit the CMakeLists.txt as follow 
```
cmake_minimum_required(VERSION 3.17)
project(<YOUR PROJECT NAME HERE>)
find_package(libmongocxx REQUIRED)
find_package(libbsoncxx REQUIRED)
include_directories(${LIBMONGOCXX_INCLUDE_DIR})
include_directories(${LIBBSONCXX_INCLUDE_DIR})
include_directories("C:/mongo-cxx-driver/include/mongocxx/v_noabi")
include_directories("C:/mongo-cxx-driver/include/bsoncxx/v_noabi")
include_directories("C:/local/boost_1_75_0")

set(CMAKE_CXX_STANDARD 17)

add_executable(untitled4 main.cpp)
target_link_libraries(<YOUR PROJECT NAME HERE> ${LIBMONGOCXX_LIBRARIES})
target_link_libraries(<YOUR PROJECT NAME HERE> ${LIBBSONCXX_LIBRARIES})

``` 
## Step 5 : Run the  test program
Add following code to main.cpp and ensure that mongo-cxx-driver is properly installed 

```
#include <iostream>

#include <bsoncxx/builder/stream/document.hpp>
#include <bsoncxx/json.hpp>

#include <mongocxx/client.hpp>
#include <mongocxx/instance.hpp>

int main(int, char**) {
    mongocxx::instance inst{};
    mongocxx::client conn{mongocxx::uri("mongodb://localhost:27017")};

    bsoncxx::builder::stream::document document{};

    auto collection = conn["testdb"]["testcollection"];
    document << "hello" << "world";
    collection.drop();
    collection.insert_one(document.view());
    auto cursor = collection.find({});

    for (auto&& doc : cursor) {
        std::cout << bsoncxx::to_json(doc) << std::endl;
    }
}
```
If everything is fine you should get a output as follow <br/>
`{ "_id" : { "$oid" : "60588a4d1f0800005e006612" }, "hello" : "world" }`


    




    
  
     
       

