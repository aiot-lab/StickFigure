# StickFigure

Official repository for StickFigure.

## Overview

**StickFigure** is a pose-only IoT camera system for privacy-aware indoor sensing. It runs human pose estimation entirely on the camera's microcontroller and streams only a compact 12-joint 2D skeleton for each detected person. Raw RGB frames never leave the device and are discarded right after processing, so downstream applications can recognize human activities without ever receiving video of the room.

The pose estimator is built for the tight memory and compute budgets of MCU-class cameras. A memory-efficient backbone keeps peak activation memory within on-chip SRAM, and a spatial readout preserves the fine detail needed to localize elbows and wrists. The model is trained on data from multiple sources with augmentations that mimic low-cost camera sensors, so it works in new rooms out of the box, with no on-site image collection or calibration.

## Code availability

The source code is being prepared for public release and will be published in this repository.
