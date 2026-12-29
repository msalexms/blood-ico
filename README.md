<p align="center"><img src=".github/header.svg" alt="blood-ico: Windows icons and cursors to RGBA" width="100%"></p>

# blood-ico

[![CI](https://github.com/msalexms/blood-ico/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-ico/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-ico?color=d3202f)](https://github.com/msalexms/blood-ico/releases) ![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-d3202f) ![Platforms](https://img.shields.io/badge/platform-Linux%20%7C%20Windows-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)
[![BloodPkg](https://bloodpkg.org/badge/msalexms/blood-ico.svg)](https://bloodpkg.org/pkg/msalexms/blood-ico/)

**Windows icons and cursors to RGBA, in plain Blood.**

An `.ico` file is a small folder of pictures: the same drawing in several sizes, each one a PNG or an old bitmap with a mask. This library lists them, helps to choose one, and decodes it to 8-bit RGBA. It does no I/O: it takes bytes.

## Features

- `.ico` and `.cur` files, with the point of a cursor that clicks.
- Bitmaps of 1, 4, 8, 16, 24 and 32 bits, with their mask or their alpha, and entries stored as PNG.
- The real size of each picture, even when the directory of the file is wrong.
- `best` chooses the picture for a size on the screen.
- Damaged files fail with an error, and never crash: they are part of its tests.

## Install

Requires Blood 0.0.26. With Blood 0.0.23, use [`v0.1.3`](https://github.com/msalexms/blood-ico/tree/v0.1.3); with Blood 0.0.19, [`v0.1.2`](https://github.com/msalexms/blood-ico/tree/v0.1.2). Blood is pre-alpha, so expect this library to change with it.

In your `package.blood`:

```blood
deps: [
    Dep { name: "ico", source: .Git { url: "https://github.com/msalexms/blood-ico", tag: "v0.1.4" } }
]
```

Then run `blood pkg lock`.

## Quick start

```blood
/// The picture of an icon to draw at `side` points.
fn icon(bytes: [u8], side: u64) -> ico.Picture fails { ico.Error } {
    let list = ico.entries(bytes)?
    let .Some(one) = ico.best(list, side) else { fail ico.Error.Malformed }
    ico.decode_entry(bytes, one)?
}
```

## API

| API | What it does |
| --- | --- |
| `is_ico(bytes)` | Whether they start as an icon or a cursor does |
| `entries(bytes)` | The list of its pictures: `w`, `h`, `bits`, `png` and `hot` |
| `best(list, side)` | The smallest that is at least `side` wide, or else the largest |
| `decode(bytes)` | The largest picture |
| `decode_entry(bytes, entry)` | One of the list |
| `Error` | `Malformed` or `Unsupported` |

## Platforms

Linux and Windows; it is plain Blood. CI tests it on Linux.

## Limits

- It doesn't write icons, and it doesn't read animated cursors (`.ani`).
- The points of a bitmap that invert what is under them are given as transparent.

## Development

```sh
blood test
```

## Related

- [blood-tiff](https://github.com/msalexms/blood-tiff): the same for TIFF pictures.
- [blood-mdblocks](https://github.com/msalexms/blood-mdblocks): Markdown to draw, whose pictures may be of this kind.

## Licence

MIT, see [LICENSE](LICENSE).
