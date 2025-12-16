cmake_minimum_required(VERSION 3.31 FATAL_ERROR)

project(wxChartDir LANGUAGES CXX)

# use at least required standard in project
if(NOT DEFINED CMAKE_CXX_STANDARD)
  set(CMAKE_CXX_STANDARD 14)
  set(CMAKE_CXX_STANDARD_REQUIRED ON)
  set(CMAKE_CXX_EXTENSIONS OFF)
endif()

set(WXCHARTDIR_EXPECTED_CXX_STD 14)
if(${CMAKE_CXX_STANDARD} LESS ${WXCHARTDIR_EXPECTED_CXX_STD})
  message(WARNING "Warning: C++ standard lower than expected [${WXCHARTDIR_EXPECTED_CXX_STD}], results may be unexpected")
endif()

# set package options
# these samples are native ChartDir and produce pngs
option(WXCHARTDIR_BUILD_CPP_SAMPLES "Build ChartDir samples" OFF)
# wxChartDir samples for wxWidgets specifically
option(WXCHARTDIR_BUILD_WXDEMO "Build wxWidgets demos" OFF)

# version according to original projects wxwidgets.lua specification
find_package(wxWidgets 3.1 REQUIRED core base)

# Chartdir imported files
add_library(chartdir SHARED IMPORTED)
set_target_properties(chartdir PROPERTIES
  IMPORTED_LOCATION ${CMAKE_CURRENT_LIST_DIR}/lib/win64/chartdir70.dll
  IMPORTED_IMPLIB ${CMAKE_CURRENT_LIST_DIR}/lib/win64/chartdir70.lib
  INTERFACE_INCLUDE_DIRECTORIES ${CMAKE_CURRENT_LIST_DIR}/include
)

# wxChartDir
add_library(wxchartviewer wxdemo/common/wxchartviewer.cpp)
target_link_libraries(wxchartviewer
  PUBLIC ${wxWidgets_LIBRARIES} chartdir
)
target_include_directories(wxchartviewer
  PUBLIC ${wxWidgets_INCLUDE_DIRS}  ${CMAKE_CURRENT_LIST_DIR}/wxdemo/common
)


# if not standalone project, add aliases
if(NOT CMAKE_SOURCE_DIR STREQUAL PROJECT_SOURCE_DIR)
  add_library(wxchartdir::chartdir ALIAS chartdir)
  add_library(wxchartdir::wxchartviewer ALIAS wxchartviewer)

  # add helper scripts to the importing project
  # Export the base directory
  set(WXCHARTDIR_ROOT_DIR "${CMAKE_CURRENT_LIST_DIR}" CACHE INTERNAL "")
  list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_LIST_DIR}/cmake")
  set(CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH} PARENT_SCOPE) # make sure it propagates to parent
endif()

add_subdirectory(cppdemo)
add_subdirectory(wxdemo)

