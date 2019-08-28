# Overview

This is the image processing pipeline to calculate plant health and size from raw images. It is roughly as follows:

raw image > petri dish (& id) detector > processed image (&id) > health & size calculator > store metrics

See issues for tasks to be completed.

## Notes

Db Schema: id, raw-image, processing-image, health, size