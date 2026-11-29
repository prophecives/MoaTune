cmake_minimum_required(VERSION 3.22)
project(MoaTune VERSION 1.0.0 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
set(CMAKE_OSX_DEPLOYMENT_TARGET "11.0" CACHE STRING "")

if(DEFINED JUCE_DIR_LOCAL)
  add_subdirectory(${JUCE_DIR_LOCAL} JUCE EXCLUDE_FROM_ALL)
else()
  include(FetchContent)
  FetchContent_Declare(JUCE GIT_REPOSITORY https://github.com/juce-framework/JUCE.git GIT_TAG 9.0.6 GIT_SHALLOW TRUE)
  FetchContent_MakeAvailable(JUCE)
endif()

juce_add_plugin(MoaTune
  PRODUCT_NAME "MoaTune"
  COMPANY_NAME "Moa"
  PLUGIN_MANUFACTURER_CODE Moaa
  PLUGIN_CODE Moat
  FORMATS VST3
  IS_SYNTH TRUE
  NEEDS_MIDI_INPUT TRUE
  VST3_CATEGORIES Instrument Synth)

target_sources(MoaTune PRIVATE Source/PluginProcessor.cpp Source/PluginEditor.cpp)

set(MOA_DEFS JUCE_WEB_BROWSER=0 JUCE_USE_CURL=0 JUCE_VST3_CAN_REPLACE_VST2=0 JUCE_DISPLAY_SPLASH_SCREEN=0)
if(UNIX AND NOT APPLE)
  list(APPEND MOA_DEFS JUCE_USE_XRANDR=0 JUCE_USE_XINERAMA=0 JUCE_USE_XCURSOR=0 JUCE_USE_XINPUT=0 JUCE_USE_XRENDER=0 JUCE_ALSA=0)
endif()
target_compile_definitions(MoaTune PUBLIC ${MOA_DEFS})

target_link_libraries(MoaTune
  PRIVATE juce::juce_audio_utils
  PUBLIC juce::juce_recommended_config_flags)

option(MOA_TESTS "Build the test program" OFF)
if(MOA_TESTS)
  add_executable(moatest Tests/test.cpp)
  target_link_libraries(moatest PRIVATE MoaTune)
  target_include_directories(moatest PRIVATE Source $<TARGET_PROPERTY:MoaTune,INCLUDE_DIRECTORIES>)
  target_compile_definitions(moatest PRIVATE $<TARGET_PROPERTY:MoaTune,COMPILE_DEFINITIONS>)
endif()
