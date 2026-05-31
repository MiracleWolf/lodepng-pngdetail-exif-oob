# Pending CVE: Integer Overflow in LodePNG pngdetail EXIF Parsing

## Summary

An integer overflow or wraparound vulnerability exists in the `pngdetail` utility of LodePNG before commit `ed6fe5825c6a4fbb7f58ab35a4231c7543cd452a`.

The issue occurs in bounds checks used when parsing metadata, including EXIF IFD parsing logic in `pngdetail.cpp`. On 32-bit systems, expressions such as `pos + len` may wrap around, causing the bounds check to incorrectly succeed. A crafted PNG file containing malformed metadata can cause `pngdetail` to perform an out-of-bounds access and crash, resulting in a denial of service.

## Vulnerability Information

| Field                | Value                                      |
| -------------------- | ------------------------------------------ |
| CVE ID               | Pending                                    |
| Vendor / Project     | LodePNG                                    |
| Product              | LodePNG                                    |
| Affected Component   | `pngdetail` utility                        |
| Affected Source File | `pngdetail.cpp`                            |
| Affected Function    | `showExifIFD()`                            |
| Vulnerability Type   | Integer overflow / integer wraparound      |
| CWE                  | CWE-190: Integer Overflow or Wraparound    |
| Impact               | Denial of service                          |
| Attack Vector        | Local                                      |
| User Interaction     | Required                                   |
| Fixed Commit         | `ed6fe5825c6a4fbb7f58ab35a4231c7543cd452a` |
| Discoverer           | MiracleWolf                                |

## Affected Versions

LodePNG versions and commits before the following fix commit are affected:

* `ed6fe5825c6a4fbb7f58ab35a4231c7543cd452a`

The issue was observed in a 32-bit build of the `pngdetail` utility.

## Technical Details

The vulnerable logic used arithmetic expressions such as:

```cpp
pos + len > size
```

or similar checks to validate whether a metadata field is within the input buffer.

On 32-bit systems, if `pos + len` overflows, the result may wrap around to a smaller value. This can cause the bounds check to incorrectly treat an out-of-range metadata field as valid.

The upstream fix introduces an overflow-safe helper:

```cpp
bool outOfBounds(uint32_t pos, uint32_t len, uint32_t size) {
  return pos > size || len > size - pos;
}
```

The vulnerable bounds checks in `pngdetail.cpp` were then replaced with calls to this helper.

Relevant parsing paths include EXIF IFD handling in `showExifIFD()`, where malformed metadata offsets and lengths may be processed.

## Impact

A crafted PNG file containing malformed metadata can cause the `pngdetail` utility to crash.

The confirmed impact is denial of service. No code execution has been confirmed.

## Proof of Concept

A proof-of-concept input was provided privately to the upstream maintainer.

For safety and coordination reasons, the PoC file is not included in this advisory at this time. It can be provided to the CVE CNA-LR or the upstream maintainer upon request.

## Reproduction

On an affected 32-bit build of `pngdetail`, run:

```bat
pngdetail.exe -apeicfz <crafted_input.png>
```

Expected result on a vulnerable build:

```text
The program crashes due to an invalid memory access while processing malformed metadata.
```

Expected result after the fix:

```text
The malformed metadata is rejected or handled without crashing.
```

## Fix

Update LodePNG to commit `ed6fe5825c6a4fbb7f58ab35a4231c7543cd452a` or later.

Upstream fix:

* https://github.com/lvandeve/lodepng/commit/ed6fe5825c6a4fbb7f58ab35a4231c7543cd452a
## Credits

Discovered and reported by MiracleWolf.

Thanks to the LodePNG maintainer for acknowledging and fixing the issue.

## References

* https://github.com/lvandeve/lodepng
* https://github.com/lvandeve/lodepng/blob/master/pngdetail.cpp
* https://github.com/lvandeve/lodepng/commit/ed6fe5825c6a4fbb7f58ab35a4231c7543cd452a
