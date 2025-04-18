## 🛠️ Build and Install Mypeloton (MySQL-Based)

You can build and install **Mypeloton**, a fork of MySQL, on a Linux system using **CMake** and **make**.

### ✅ Prerequisites

First, install the required development tools and libraries:

```bash
sudo apt update
sudo apt install -y \
  build-essential \
  cmake \
  bison \
  libncurses5-dev \
  libssl-dev \
  libboost-all-dev \
  libevent-dev \
  pkg-config \
  git
```






### 📥 Step 1: Clone the Repository
Clone the Mypeloton repository and checkout the 8.0 branch:

```bash
git clone https://github.com/w1397800/Mypeloton.git
cd Mypeloton
git checkout 8.0
```
### ⚙️ Step 2: Configure with CMake
Create a separate build directory and configure the project with CMake using Makefiles:

```bash
mkdir build
cd build

cmake .. \
  -DCMAKE_BUILD_TYPE=Release \
  -DWITH_DEBUG=OFF \
  -DWITH_UNIT_TESTS=OFF \
  -DCMAKE_INSTALL_PREFIX=/usr/local/mypeloton \
  -G "Unix Makefiles"
```
You can change the install prefix (/usr/local/mypeloton) to any desired directory.

### 🧱 Step 3: Build the Project with Make
Now, use make to build the project:

```bash


make -j$(nproc)
```
The -j$(nproc) flag ensures that make uses all available CPU cores to speed up the build process.

### 📦 Step 4: Install Mypeloton
Once the build is complete, install Mypeloton to the specified location:

```bash


sudo make install
```
### 🗃️ Step 5: Initialize the Data Directory
Initialize the MySQL data directory with:

```bash


cd /usr/local/mypeloton
sudo mkdir data
sudo bin/mysq
```
