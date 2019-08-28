# Overview

This is the image processing pipeline to calculate plant health and size from raw images. It is roughly as follows:

raw image > petri dish (& id) detector > health & size calculator > store metrics to db

See issues for tasks to be completed.

## Notes

Db Schema: id, raw-image, processing-image, health, size