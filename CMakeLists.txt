cmake_minimum_required(VERSION 2.8)

SET(PROJECT_NAME
        spendkey)

project(${PROJECT_NAME})

set(CMAKE_CXX_FLAGS
        "${CMAKE_CXX_FLAGS} -std=c++17")

set(STATIC_FLAGS "-static-libgcc -static-libstdc++")


# find boost
find_package(Boost COMPONENTS
        system
        filesystem
        thread
        date_time
        chrono
        regex
        serialization
        program_options
        REQUIRED)

# include boost headers
include_directories(${Boost_INCLUDE_DIRS})


#CHANGE THIS!!!!   set location of monero static libraries
set(MONERO_LIBS_DIR
        ../monero/build/Linux/release-v0.18/release/lib)

# CHANGE THIS!!!!  set location of moneroheaders
set(MONERO_HEADERS_DIR
        ../monero)


# include monero headers
include_directories(
        ${MONERO_HEADERS_DIR}/src
        ${MONERO_HEADERS_DIR}/external
        ${MONERO_HEADERS_DIR}/build
        ${MONERO_HEADERS_DIR}/contrib/epee/include
        ${MONERO_HEADERS_DIR}/external/easylogging++
        ${MONERO_HEADERS_DIR}/external/db_drivers/liblmdb)

if(APPLE)
    include_directories(/usr/local/opt/openssl/include)
    link_directories(/usr/local/opt/openssl/lib)
endif()


find_package(OpenSSL REQUIRED)
message(STATUS "Using OpenSSL include dir at ${OPENSSL_INCLUDE_DIR}")
include_directories(${OPENSSL_INCLUDE_DIR})
if(STATIC AND NOT IOS)
  if(UNIX)
    set(OPENSSL_LIBRARIES "${OPENSSL_LIBRARIES};${CMAKE_DL_LIBS};${CMAKE_THREAD_LIBS_INIT}")
  endif()
endif()

if (WIN32)
  list(APPEND OPENSSL_LIBRARIES ws2_32 crypt32)
endif()


set(DEFAULT_STACK_TRACE OFF)
set(STACK_TRACE_LIB "easylogging++") # for diag output only
set(LIBUNWIND_LIBRARIES "")


option(STACK_TRACE "Install a hook that dumps stack on exception" ${DEFAULT_STACK_TRACE})

if(STACK_TRACE)
  message(STATUS "Stack trace on exception enabled (using ${STACK_TRACE_LIB})")
else()
  message(STATUS "Stack trace on exception disabled")
endif()


add_definitions(-DAUTO_INITIALIZE_EASYLOGGINGPP)

# get individual monero static libraries
# that are needed in this project

add_library(common STATIC IMPORTED)
set_property(TARGET common PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/libcommon.a)

add_library(blocks STATIC IMPORTED)
set_property(TARGET blocks PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/libblocks.a)

add_library(cryptoxmr STATIC IMPORTED)
set_property(TARGET cryptoxmr
        PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/libcryptonote_basic.a)

add_library(cncrypto STATIC IMPORTED)
set_property(TARGET cncrypto
        PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/libcncrypto.a)

# Add missing crypto library that contains the cryptographic functions
add_library(libcrypto STATIC IMPORTED)
set_property(TARGET libcrypto
        PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/libcrypto.a)

add_library(walletcrypto STATIC IMPORTED)
set_property(TARGET walletcrypto
        PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/libwallet-crypto.a)

add_library(ringct_basic STATIC IMPORTED)
set_property(TARGET ringct_basic
        PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/libringct_basic.a)

add_library(cryptonote_basic STATIC IMPORTED)
set_property(TARGET cryptonote_basic
        PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/libcryptonote_format_utils_basic.a)

add_library(cryptonote_core STATIC IMPORTED)
set_property(TARGET cryptonote_core
        PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/libcryptonote_core.a)

add_library(cryptonote_protocol STATIC IMPORTED)
set_property(TARGET cryptonote_protocol
        PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/libcryptonote_protocol.a)

add_library(randomx STATIC IMPORTED)
set_property(TARGET randomx
        PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/librandomx.a)

add_library(mnemonics STATIC IMPORTED)
set_property(TARGET mnemonics
        PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/libmnemonics.a)

add_library(epee STATIC IMPORTED)
set_property(TARGET epee
        PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/libepee.a)

add_library(easylogging++ STATIC IMPORTED)
set_property(TARGET easylogging++
        PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/libeasylogging.a)

add_library(blockchain_db STATIC IMPORTED)
set_property(TARGET blockchain_db
        PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/libblockchain_db.a)

add_library(lmdb STATIC IMPORTED)
set_property(TARGET lmdb
        PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/liblmdb.a)

add_library(lmdblib STATIC IMPORTED)
set_property(TARGET lmdblib
        PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/liblmdb_lib.a)

add_library(device STATIC IMPORTED)
set_property(TARGET device
        PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/libdevice.a)

add_library(trezor STATIC IMPORTED)
set_property(TARGET trezor
        PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/libdevice_trezor.a)

add_library(ringct STATIC IMPORTED)
set_property(TARGET ringct
        PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/libringct.a)

add_library(wallet STATIC IMPORTED)
set_property(TARGET wallet
        PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/libwallet.a)

add_library(version STATIC IMPORTED)
set_property(TARGET version
        PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/libversion.a)

add_library(qrcodegen STATIC IMPORTED)
set_property(TARGET qrcodegen
        PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/libqrcodegen.a)

add_library(multisig STATIC IMPORTED)
set_property(TARGET multisig
        PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/libmultisig.a)

add_library(checkpoints STATIC IMPORTED)
set_property(TARGET checkpoints
        PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/libcheckpoints.a)

add_library(serial STATIC IMPORTED)
set_property(TARGET serial
        PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/libserialization.a)

add_library(net STATIC IMPORTED)
set_property(TARGET net
        PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/libhardforks.a)

add_library(epread STATIC IMPORTED)
set_property(TARGET epread
        PROPERTY IMPORTED_LOCATION ${MONERO_LIBS_DIR}/libminiupnpc.a)

# add src/ subfolder
add_subdirectory(src/)

# speficie source files
set(SOURCE_FILES
        main.cpp)

# make executable called xmreg01
add_executable(${PROJECT_NAME}
        ${SOURCE_FILES})


# link our exexutable xmreg01 against
# libraries
target_link_libraries(${PROJECT_NAME}
        myxrm
        cryptoxmr
        
        cryptonote_core
        cryptonote_protocol
        cryptonote_basic
        cncrypto
        wallet
        blockchain_db
        blocks
        lmdb
        ringct
        ringct_basic
        common
        mnemonics
        epee
        ${Boost_LIBRARIES}
        pthread
        unbound
        unwind
        device
        #trezor
        dl
        walletcrypto
        version
        randomx
        qrcodegen
        multisig
        net
        #epread
        easylogging++
        ssl
        crypto
        hidapi-libusb
        sodium     
        )
