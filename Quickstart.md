# Quickstart Guide

This is a quick guide to get the source, compile all the features and run a simulation.

## Install Pre-Requisites

##### Install Gazebo

The project uses Gazebo as simulation environment, so it needs to be installed if that feature is desired. Check your distro for available packages for gazebo. If none is available, the last stable version can be obtained at [gazebosim.org] (http://gazebosim.org/).

##### Download MAVLink Headers

The project submodule `mavlink-vehicles` is dependent on MAVLink headers, so make sure it is available on the system. They are available at the project's [github page] (https://github.com/mavlink/mavlink).

##### Install Ardupilot

The project supports Ardupilot and PX4 as autopilots. For this quick guide we will be using Ardupilot. The project is available at the project's [github page] (https://github.com/ArduPilot/ardupilot). Check Ardupilot's project wiki for instructions on how to build and install.

## Get the Source

    git clone https://github.com/01org/collision-avoidance-library
    git submodule update --init --recursive

## Compiling

The project use CMake as build system and does not support in-tree build. As such, create a separate folder before building.

    mkdir build && cd $_
    cmake -DWITH_REALSENSE=ON -DWITH_GAZEBO=ON -DWITH_VDEBUG=ON -DWITH_TOOLS=ON -DWITH_SAMPLES=ON ..
    make -j4
    make install

## Running the Simulation

The project provides a simple script to automate the process of running the autopilot, running gazebo, running coav-control and linking it all together. The script is called **coav-sim.sh** and can be found in the `testbed` directory.
The following command will start a simulation using Gazebo RealSense and sensor, Simple Detector as detector, Stop Avoidance as avoidance strategy and Ardupilot as autopilot:

    AUTOPILOT=AP_APM ./coav-sim.sh -a QC_STOP_AVOIDANCE -d DI_SIMPLE -s ST_GAZEBO_REALSENSE

The simulation will start only gazebo server. To see the simulation in Gazebo's graphical interface, open a separate terminal an run the command:

    gzclient



