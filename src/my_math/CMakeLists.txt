add_library(my_math STATIC 
    my_math.cpp
    my_math.hpp
)

target_include_directories(my_math PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
target_link_libraries(my_math PRIVATE ZLIB::ZLIB)
