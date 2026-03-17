cmake_minimum_required(VERSION 3.10)
project(cli-template)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Mac için OpenSSL'in Homebrew yolunu belirt (M serisi işlemciler ve Intel için)
set(OPENSSL_ROOT_DIR "/opt/homebrew/opt/openssl" "/usr/local/opt/openssl")

# Find OpenSSL
find_package(OpenSSL REQUIRED)

# Source files
set(SOURCES
    src/main.cpp
    src/cli.cpp
    src/password_hasher.cpp
)

# Executable
add_executable(cli-template ${SOURCES})

# Target Include Directories
target_include_directories(cli-template PRIVATE src)

# Link OpenSSL
target_link_libraries(cli-template PRIVATE OpenSSL::SSL OpenSSL::Crypto)
