# Devices

A new device can be defined by creating a source file in `device`. The functionality the device file must provide is detailed in [`shared/sunneed_device_interface.h`](https://github.com/gwsystems/sunneed/blob/master/src/shared/sunneed_device_interface.h).

## API

### init

`init` is run once at load-time (during sunneed's startup process).

### get

**TODO** Deprecate this.

Does nothing.

### power_consumption

**TODO** Deprecate this like `get`.

Returns a double.

### device_type_kind

An instance of type `suneed_device_type` that defines how sunneed should interact with this device. See [Device Types](#device-types)

### get_device_type_data

Returns an instance of one of the `device_type_*` structs defined in `sunneed_device_type.h`. This must correspond with the `device_type_kind`.

## Device types

There is currently one device type:

* `DEVICE_TYPE_FILE_LOCK`: This device takes ownership of one or more files. A tenant writing to that file incurs a power cost.