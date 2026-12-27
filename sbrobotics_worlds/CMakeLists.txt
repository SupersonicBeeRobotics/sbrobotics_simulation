cmake_minimum_required(VERSION 3.10)
project(sbrobotics_worlds)

find_package(ament_cmake REQUIRED)

install(
  DIRECTORY config worlds
  DESTINATION share/${PROJECT_NAME}
)

ament_package()
