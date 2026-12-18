cmake_minimum_required(VERSION 3.16)
project(regxmllibc LANGUAGES CXX)

include(GNUInstallDirs)
include(CMakePackageConfigHelpers)
include(CTest)

# Xerces-C++ can come from the system (e.g. apt, Homebrew) or from vcpkg (see vcpkg.json)
find_package(XercesC REQUIRED)

#library

file(GLOB_RECURSE SRC_FILES src/main/cpp/*.cpp src/main/cpp/*.h)
add_library(${PROJECT_NAME} ${SRC_FILES})
add_library(${PROJECT_NAME}::${PROJECT_NAME} ALIAS ${PROJECT_NAME})

# the public headers include Xerces-C++ headers, which require C++11 as of Xerces-C++ 3.2
target_compile_features(${PROJECT_NAME} PUBLIC cxx_std_11)
target_include_directories(${PROJECT_NAME} PUBLIC
	$<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/src/main/cpp>
	$<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)
target_link_libraries(${PROJECT_NAME} PUBLIC XercesC::XercesC)

source_group(TREE ${CMAKE_CURRENT_SOURCE_DIR}/src/main/cpp/com FILES ${SRC_FILES})

#tools

add_executable(RegXMLDump src/tools/RegXMLDump.cpp)
target_compile_features(RegXMLDump PRIVATE cxx_std_17)
target_link_libraries(RegXMLDump PRIVATE ${PROJECT_NAME})

#unit tests

if(BUILD_TESTING)

	# test fixtures are shared with the other language implementations; see /test-resources and /resources
	set(TEST_RESOURCES_DIR "${CMAKE_CURRENT_BINARY_DIR}/resources")
	file(COPY "${CMAKE_CURRENT_SOURCE_DIR}/../test-resources/" DESTINATION "${TEST_RESOURCES_DIR}")
	file(COPY "${CMAKE_CURRENT_SOURCE_DIR}/../resources/registers" "${CMAKE_CURRENT_SOURCE_DIR}/../resources/regxml-dicts" DESTINATION "${TEST_RESOURCES_DIR}")

	file(GLOB_RECURSE UNIT_TESTS src/test/cpp/*.cpp)

	foreach(UNIT_TEST_PATH ${UNIT_TESTS})
		get_filename_component(UNIT_TEST_NAME ${UNIT_TEST_PATH} NAME_WE)
		add_executable(${UNIT_TEST_NAME} ${UNIT_TEST_PATH})
		target_link_libraries(${UNIT_TEST_NAME} PRIVATE ${PROJECT_NAME})
		add_test(NAME ${UNIT_TEST_NAME} COMMAND ${UNIT_TEST_NAME} WORKING_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}")
	endforeach()

	# RegXMLDump must run to completion without error on each test MXF file

	file(GLOB REGXMLDUMP_TEST_FILES "${CMAKE_CURRENT_SOURCE_DIR}/../test-resources/mxf-files/*.mxf")

	foreach(MXF_PATH ${REGXMLDUMP_TEST_FILES})
		get_filename_component(MXF_NAME ${MXF_PATH} NAME)
		add_test(NAME RegXMLDump_${MXF_NAME}
			COMMAND RegXMLDump -d resources/regxml-dicts -i resources/mxf-files/${MXF_NAME}
			WORKING_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}")
	endforeach()

endif()

#install

install(TARGETS ${PROJECT_NAME} EXPORT ${PROJECT_NAME}Targets)
install(DIRECTORY src/main/cpp/com DESTINATION ${CMAKE_INSTALL_INCLUDEDIR} FILES_MATCHING PATTERN "*.h")

# find_package(regxmllibc) and link to regxmllibc::regxmllibc

set(CONFIG_INSTALL_DIR ${CMAKE_INSTALL_LIBDIR}/cmake/${PROJECT_NAME})
install(EXPORT ${PROJECT_NAME}Targets NAMESPACE ${PROJECT_NAME}:: DESTINATION ${CONFIG_INSTALL_DIR})
configure_package_config_file(${PROJECT_NAME}Config.cmake.in
	"${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}Config.cmake"
	INSTALL_DESTINATION ${CONFIG_INSTALL_DIR}
)
install(FILES "${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}Config.cmake" DESTINATION ${CONFIG_INSTALL_DIR})
