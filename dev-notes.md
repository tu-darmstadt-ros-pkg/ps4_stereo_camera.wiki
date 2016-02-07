# CPU consumption 

Prior to removal of memcpy:
* Driver only: ~8%
* Single mono image: ~18.5%
* Two mono images: ~30.5%

After removal of memcpy:
* Driver only: ~2%
* Single mono image: ~11%
* Two mono images: ~20.0%

# Device Info

```
kohlbrecher@kohlbrecher-i7:~$ uvcdynctrl -f
Listing available frame formats for device video0:
Pixel format: YUYV (YUV 4:2:2 (YUYV); MIME type: video/x-raw-yuv)
  Frame size: 3448x808
    Frame rates: 60, 30, 15, 8
  Frame size: 1748x408
    Frame rates: 120, 60, 30, 15, 8
  Frame size: 898x200
    Frame intervals: 20833/5000000, 1/120, 1/60, 1/30
```
```
kohlbrecher@kohlbrecher-i7:~$ v4l2-ctl --list-formats-ext
ioctl: VIDIOC_ENUM_FMT
	Index       : 0
	Type        : Video Capture
	Pixel Format: 'YUYV'
	Name        : YUV 4:2:2 (YUYV)
		Size: Discrete 3448x808
			Interval: Discrete 0.017s (60.000 fps)
			Interval: Discrete 0.033s (30.000 fps)
			Interval: Discrete 0.067s (15.000 fps)
			Interval: Discrete 0.125s (8.000 fps)
		Size: Discrete 1748x408
			Interval: Discrete 0.008s (120.000 fps)
			Interval: Discrete 0.017s (60.000 fps)
			Interval: Discrete 0.033s (30.000 fps)
			Interval: Discrete 0.067s (15.000 fps)
			Interval: Discrete 0.125s (8.000 fps)
		Size: Discrete 898x200
			Interval: Discrete 0.004s (240.004 fps)
			Interval: Discrete 0.008s (120.000 fps)
			Interval: Discrete 0.017s (60.000 fps)
			Interval: Discrete 0.033s (30.000 fps)
```
```
kohlbrecher@kohlbrecher-i7:~$ uvcdynctrl -l
Listing available devices:
  video0   USB Camera-OV580
    Media controller device: /dev/media0
    Entity 1: USB Camera-OV580. Type: 65537, Revision: 0, Flags: 1, Group-id: 0, Pads: 1, Links: 0
      Device node
      Entity: 1, Pad 0, Flags: 1
    Entity 2: USB Camera-OV580. Type: 131072, Revision: 0, Flags: 0, Group-id: 0, Pads: 2, Links: 1
      Subdevice:       Entity: 2, Pad 0, Flags: 1
      Entity: 2, Pad 1, Flags: 2
      Out link: Source pad { Entity: 2, Index: 1, Flags: 2 } => Sink pad { Entity: 1, Index: 0, Flags: 1 }
    Entity 3: Camera 1. Type: 131072, Revision: 0, Flags: 0, Group-id: 0, Pads: 1, Links: 2
      Subdevice:       Entity: 3, Pad 0, Flags: 2
      Out link: Source pad { Entity: 3, Index: 0, Flags: 2 } => Sink pad { Entity: 2, Index: 0, Flags: 1 }
      Out link: Source pad { Entity: 3, Index: 0, Flags: 2 } => Sink pad { Entity: 4, Index: 0, Flags: 1 }
    Entity 4: USB Camera-OV580. Type: 131072, Revision: 0, Flags: 0, Group-id: 0, Pads: 2, Links: 0
      Subdevice:       Entity: 4, Pad 0, Flags: 1
      Entity: 4, Pad 1, Flags: 2
```

