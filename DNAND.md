# DNAND Flags

DNAND page size: `0x200` byte

| Flag | Page | Page内 offset | 比較長 | 絶対 byte offset |
|---|---:|---:|---:|---:|
| `kcfactoryflag` | `1` | `0x00` | `13` (`0x0D`) | `0x200` |
| `kcfactorymodeflag` | `1` | `0x20` | `17` (`0x11`) | `0x220` |
| `kcforcefactoryflag` | `1` | `0x40` | `18` (`0x12`) | `0x240` |
| `kcforcemetaflag` | `1` | `0x40` | `15` (`0x0F`) | `0x240` |

`kcforcefactoryflag` と `kcforcemetaflag` は、どちらも絶対 byte offset `0x240` を使用します。
- kcforcemetaflagはあんまり意味は無いので基本的にはそれ以外の3個が有用になります。
