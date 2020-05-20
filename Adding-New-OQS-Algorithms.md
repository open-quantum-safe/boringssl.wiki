If an algorithm is provided by liboqs but has not been listed as being supported by OQS-BoringSSL, it can be added to the fork through a "templating" mechanism that automatically adds the required code to the code base. To add a key-exchange or digital signature algorithm (all steps assume the project root directory to be the starting point):

1. Add the algorithm metadata to `oqs-template/generate.yml` (following the conventions established therein)
2. Run `python3 oqs-template/generate.py`
3. Navigate to `crypto/obj` and run `go run objects.go` to re-generate the object-related files (`obj_dat.h`, `obj_mac.num`, `obj_mac.h`)

Note that with respect to OID assignment for digital signature algorithms, we prefer the use of the [1.3.9999](http://oid-info.com/get/1.3.9999) space.