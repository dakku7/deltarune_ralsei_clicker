cmake_minimum_required(VERSION 3.20)
project(clicker_ralsei)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED on)

set(dir_ "${CMAKE_CURRENT_SOURCE_DIR}/clicker_ralsei")
set(SFML_DIR "D:/SFML-2.6.2/lib/cmake/SFML")

find_package(SFML 2.6.2 COMPONENTS graphics audio REQUIRED)

add_executable(clicker_game "${dir_}/main.cpp"
	"${dir_}/AssetManager.cpp"
	"${dir_}/Animation.cpp"
	"${dir_}/Animation+.cpp"
	"${dir_}/Button.cpp"
	"${dir_}/LevelSys.cpp"
	"${dir_}/Options.cpp"
	"${dir_}/Text.cpp"
	"${dir_}/Tree.cpp"
	"${dir_}/Player.cpp"
	"${dir_}/Backup.cpp"
	"${dir_}/Menu.cpp"
	"${dir_}/mini_game.cpp"
	"${dir_}/Scene.cpp"
	"${dir_}/Game.cpp"
	"${dir_}/Heart.cpp"
	"${dir_}/Ralsei.cpp"
)

if(WIN32)
	set_target_properties(clicker_game PROPERTIES WIN32_EXECUTABLE $<$<CONFIG:Release>:TRUE>) 
endif()

if(MSVC)
	target_link_options(clicker_game PRIVATE $<$<CONFIG:Release>:/ENTRY:mainCRTStartup>)
endif()

add_custom_command(TARGET clicker_game POST_BUILD
	COMMAND ${CMAKE_COMMAND} -E copy_directory
	"${dir_}/Textures"
	"$<TARGET_FILE_DIR:clicker_game>/Textures"
	
	COMMAND ${CMAKE_COMMAND} -E copy_directory
	"${dir_}/Audio"
	"$<TARGET_FILE_DIR:clicker_game>/Audio"
	
	COMMAND ${CMAKE_COMMAND} -E copy_directory
	"${dir_}/Data"
	"$<TARGET_FILE_DIR:clicker_game>/Data"
)

target_link_libraries(clicker_game PRIVATE
	sfml-graphics
	sfml-audio
)

target_include_directories(clicker_game PRIVATE "${dir_}")