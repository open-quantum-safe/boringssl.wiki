If an algorithm is provided by [liboqs](https://github.com/open-quantum-safe/liboqs) but is not listed as being supported by OQS-boringssl, it can still be used changing the build configuration as follows:

To add a key-exchange or digital signature algorithm (the steps below assume the project root directory to be the starting point):

1. Add the algorithm metadata to `oqs_template/generate.yml` (following the conventions established therein)
2. Run `python3 oqs_template/generate.py`
3. Navigate to `crypto/obj` and run `go run objects.go` to re-generate the object-related files (`obj_dat.h`, `obj_mac.num`, `obj_mac.h`). Note that `go run objects.go` requires `clang-format 8` or greater to run successfully (see https://github.com/open-quantum-safe/boringssl/issues/74#issuecomment-946765187)