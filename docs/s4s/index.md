# bigair S4S

取得時刻とDevice UUIDを保持して送信します。以下にProfileごとのMQTTトピックと固定入力を示します。

## bigair/camera-segment/v1

`s4s/v1/bigair/camera-segment/v1/a7449b5e-92ed-4d94-97b4-5e45b7be132a/cam1/event`

```json
[
  {
    "bt": 1796259600,
    "n": "meta/boot_id",
    "vs": "11e1ca32-cab9-4000-ba09-101030201015"
  },
  {
    "n": "meta/seq",
    "u": "count",
    "v": 0
  },
  {
    "n": "event/name",
    "vs": "segment_uploaded"
  },
  {
    "n": "media/id",
    "vs": "11e1ca32-cab9-4000-ba09-101030201015"
  },
  {
    "n": "media/duration",
    "u": "s",
    "v": 2
  },
  {
    "n": "segment/upload",
    "vs": "01e1ca32-cab9-4000-ba09-101030201015"
  },
  {
    "n": "segment/bytes",
    "u": "B",
    "v": 100000
  },
  {
    "n": "segment/frames",
    "u": "count",
    "v": 50
  },
  {
    "n": "segment/sha256",
    "vs": "abababababababababababababababababababababababababababababababab"
  },
  {
    "n": "segment/codec",
    "vs": "h264"
  },
  {
    "n": "segment/projection",
    "vs": "flat"
  },
  {
    "n": "segment/clock",
    "vs": "estimated"
  },
  {
    "n": "segment/uncertainty",
    "u": "s",
    "v": 0.02
  }
]
```

## bigair/camera/v1

`s4s/v1/bigair/camera/v1/a7449b5e-92ed-4d94-97b4-5e45b7be132a/jump-main/event`

```json
[
  {
    "bt": 1796259603.25,
    "n": "meta/boot_id",
    "vs": "boot-jump-main-a"
  },
  {
    "n": "meta/seq",
    "u": "count",
    "v": 110
  },
  {
    "n": "event/name",
    "vs": "marker"
  },
  {
    "n": "media/id",
    "vs": "rec-jump-main-a-001"
  }
]
```

## bigair/skier/v1

`s4s/v1/bigair/skier/v1/D020/001/periodic`

```json
[
  {
    "bt": 1796083200,
    "n": "meta/boot_id",
    "vs": "boot-d017-20261201-a"
  },
  {
    "n": "meta/seq",
    "u": "count",
    "v": 42
  },
  {
    "n": "imu/ax",
    "u": "m/s2",
    "v": 0.980665
  },
  {
    "n": "imu/ay",
    "u": "m/s2",
    "v": 0.0
  },
  {
    "n": "imu/az",
    "u": "m/s2",
    "v": 9.80665
  },
  {
    "n": "meta/seq",
    "u": "count",
    "t": 0.1,
    "v": 43
  },
  {
    "n": "imu/ax",
    "u": "m/s2",
    "t": 0.1,
    "v": 1.96133
  },
  {
    "n": "imu/ay",
    "u": "m/s2",
    "t": 0.1,
    "v": 0.0
  },
  {
    "n": "imu/az",
    "u": "m/s2",
    "t": 0.1,
    "v": 10.787315
  }
]
```

## bigair/skier/v2

`s4s/v1/bigair/skier/v2/e70e01bd-7623-4c97-b6fa-d7b7f98017ce/001/event`

```json
[
  {
    "n": "meta/boot_id",
    "vs": "boot-a",
    "bt": 1796083203
  },
  {
    "n": "meta/seq",
    "u": "count",
    "v": 3
  },
  {
    "n": "event/name",
    "vs": "jump_assessed"
  },
  {
    "n": "jump/id",
    "vs": "jump-7"
  },
  {
    "n": "jump/decision",
    "vs": "complete"
  },
  {
    "n": "jump/takeoff_seq",
    "v": 1,
    "u": "count"
  },
  {
    "n": "jump/landing_seq",
    "v": 2,
    "u": "count"
  }
]
```

