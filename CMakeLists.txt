cmake_minimum_required(VERSION 3.16)

project(hello-cmake LANGUAGES C)

if(CMAKE_C_COMPILER_ID MATCHES "GNU|Clang")
	configure_file(
		"${CMAKE_SOURCE_DIR}/cmake/diagnostics-launcher.sh.in"
		"${CMAKE_BINARY_DIR}/diagnostics-launcher.sh"
		@ONLY
	)
	file(CHMOD "${CMAKE_BINARY_DIR}/diagnostics-launcher.sh"
		PERMISSIONS
			OWNER_READ OWNER_WRITE OWNER_EXECUTE
			GROUP_READ GROUP_EXECUTE
			WORLD_READ WORLD_EXECUTE
	)
	set(CMAKE_C_COMPILER_LAUNCHER "${CMAKE_BINARY_DIR}/diagnostics-launcher.sh")
endif()

add_executable(hello src/main.c)

#if(CMAKE_C_COMPILER_ID MATCHES "GNU|Clang")
#	# Rewrite absolute source paths to project-root-relative paths in diagnostics.
#	target_compile_options(hello PRIVATE
#		"-ffile-prefix-map=${CMAKE_SOURCE_DIR}=."
#		"-fmacro-prefix-map=${CMAKE_SOURCE_DIR}=."
#	)
#endif()
