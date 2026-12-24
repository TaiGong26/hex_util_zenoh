<h1 align="center">Policy Protocol Reference</h1>

---

# Overview

`hex_util_zenoh.proto_util` defines the policy frame schemas and the `msgpack` transport helpers. Frames are ordinary Python dictionaries whose keys and value types are described by `TypedDict` classes. The schema module declares the fields; the parser module packs and unpacks frames and checks declared keys.

All protocol symbols are importable from `hex_util_zenoh.proto_util`:

```python
from hex_util_zenoh.proto_util import (
    NS_PER_SEC,
    ArmPayload,
    CameraPayload,
    DualArmActionManipFrame,
    HeaderStamp,
    ImagePayload,
    InferenceFrame,
    ObservationFrame,
    check_frame,
    frame_keys,
    ns_to_stamp,
    pack,
    stamp_to_ns,
    unpack,
)
```

## Transport

Frames are encoded as a single `msgpack` map:

- `pack` calls `msgpack.packb(frame, use_bin_type=True)` and returns `bytes`.
- `unpack` calls `msgpack.unpackb(payload, raw=False)` and requires the decoded top-level value to be a dictionary.
- `msgpack` stores `bytes` values as binary, so `ImagePayload.data` round-trips without text decoding.

`pack` and `unpack` do not validate the schema. Call `check_frame` explicitly after decoding when the expected frame type is known.

---

# Frame Schemas

All `TypedDict` classes are total: every listed key must be present in the mapping. Nested dictionaries (`camera`, `arm`, `grip`) are keyed by model field names and are not fixed by the schema.

## `HeaderStamp`

| Field | Type | Description |
|---|---|---|
| `secs` | `int` | Whole seconds. |
| `nsecs` | `int` | Nanoseconds within the second. |

## `ImagePayload`

| Field | Type | Description |
|---|---|---|
| `encoding` | `str` | `"jpeg"` for colour images, `"mono16"` for depth images. |
| `width` | `int` | Image width in pixels. |
| `height` | `int` | Image height in pixels. |
| `data` | `bytes` | Encoded or raw image bytes. |

## `CameraPayload`

| Field | Type | Description |
|---|---|---|
| `rgb` | `ImagePayload` | Colour frame. |
| `depth` | `ImagePayload \| None` | Depth frame when the camera provides one; otherwise `None`. |

## `ArmPayload`

| Field | Type | Description |
|---|---|---|
| `pos` | `list[float]` | Joint positions. |
| `vel` | `list[float]` | Joint velocities. |
| `eff` | `list[float]` | Joint efforts. |
| `pose` | `list[float]` | End-effector pose in `[x, y, z, qw, qx, qy, qz]` order: position `[x, y, z]` followed by quaternion `[qw, qx, qy, qz]`. |
| `grip_pos` | `list[float]` | Gripper position. |
| `grip_vel` | `list[float]` | Gripper velocity. |
| `grip_eff` | `list[float]` | Gripper effort. |

## `ObservationFrame`

| Field | Type | Description |
|---|---|---|
| `header` | `HeaderStamp` | Frame stamp produced by the observation layer. |
| `camera` | `dict[str, CameraPayload]` | Camera payloads keyed by model field name. |
| `arm` | `dict[str, ArmPayload]` | Arm payloads keyed by model field name. |

## `InferenceFrame`

| Field | Type | Description |
|---|---|---|
| `inference_enabled` | `bool` | Whether the client is publishing observations and accepting action chunks. |

## `DualArmActionManipFrame`

| Field | Type | Description |
|---|---|---|
| `header` | `HeaderStamp` | Header of the previous observation frame that triggered inference (its `ObservationFrame.header`), not the action chunk time. |
| `chunk_step_interval_ms` | `int` | Interval between actions in a single action chunk, in milliseconds. |
| `action_mode` | `str` | How the client converts model output steps into control commands: `"abs"`, `"delta"` or `"diff"`. |
| `arm_ctrl_mode` | `str` | Target control quantity of arm steps: `"pos"` or `"ee"`. `"ee"` control is not supported yet. |
| `arm` | `dict[str, list[list[float]]]` | Arm steps keyed by model field name, each of shape `(steps, dof)`. The schema defines `(arm_ctrl_mode, action_mode)` pairs `("pos", "abs")`, `("pos", "delta")`, `("pos", "diff")`, `("ee", "abs")` and `("ee", "delta")`. |
| `grip` | `dict[str, list[list[float]]]` | Gripper steps keyed by model field name, each of shape `(steps, dof)`. |

---

# Pack and Check Helpers

| Symbol | Description |
|---|---|
| `NS_PER_SEC` | Nanoseconds per second (`1_000_000_000`). |
| `pack(frame: dict) -> bytes` | Serialise a frame with `msgpack.packb(frame, use_bin_type=True)`. Raises `ValueError` (`msgpack encode failed: ...`) when the frame contains a value `msgpack` cannot encode. |
| `unpack(payload: bytes) -> dict` | Deserialise a `msgpack` payload with `msgpack.unpackb(payload, raw=False)`. Raises `ValueError` (`msgpack decode failed: ...`) for invalid payloads, or `ValueError` (`frame is <type>, expected a mapping`) when the top-level value is not a dictionary. |
| `frame_keys(frame_type: type) -> frozenset` | Return the union of keys declared by a `TypedDict` through `__required_keys__` and `__optional_keys__`. |
| `check_frame(frame: dict, frame_type: type) -> None` | Check that every key declared by `frame_type` is present in `frame`. Raises `ValueError` (`missing fields [...]`) when a key is absent. The check does not validate value types or reject extra keys. |
| `stamp_to_ns(stamp: Mapping[str, int]) -> int` | Convert `{"secs": ..., "nsecs": ...}` to nanoseconds. Raises `ValueError` when the mapping does not have exactly `secs` and `nsecs`. |
| `ns_to_stamp(stamp_ns: int) -> HeaderStamp` | Convert nanoseconds to a `HeaderStamp` mapping with `secs` and `nsecs`. |

---

# Example

```python
from hex_util_zenoh.proto_util import (
    DualArmActionManipFrame,
    ObservationFrame,
    check_frame,
    pack,
    unpack,
)

observation: ObservationFrame = {
    "header": {"secs": 1, "nsecs": 250_000_000},
    "camera": {
        "overhead": {
            "rgb": {
                "encoding": "jpeg",
                "width": 640,
                "height": 480,
                "data": b"...",
            },
            "depth": None,
        },
    },
    "arm": {
        "left": {
            "pos": [0.0] * 6,
            "vel": [0.0] * 6,
            "eff": [0.0] * 6,
            "pose": [0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0],
            "grip_pos": [0.0],
            "grip_vel": [0.0],
            "grip_eff": [0.0],
        },
    },
}

payload = pack(observation)
decoded = unpack(payload)
check_frame(decoded, ObservationFrame)

action: DualArmActionManipFrame = {
    "header": {"secs": 1, "nsecs": 250_000_000},
    "chunk_step_interval_ms": 20,
    "action_mode": "delta",
    "arm_ctrl_mode": "pos",
    "arm": {"left": [[0.0] * 6]},
    "grip": {"left": [[0.0]]},
}

check_frame(action, DualArmActionManipFrame)
action_payload = pack(action)
```

---

# Notes

- `check_frame` checks key presence only; callers remain responsible for value types, shapes and mode combinations.
- `unpack` rejects top-level payloads that decode to anything other than a dictionary.
- `HeaderStamp` uses integer seconds and nanoseconds; use `stamp_to_ns` and `ns_to_stamp` to convert between stamps and a single nanosecond value.
- `DualArmActionManipFrame.header` is the `ObservationFrame.header` of the previous observation frame that triggered inference, not the chunk generation time.
