# Effective-group prediction product package

Clean source `bc5fe8a27cb5a1cc1d39e3d484139b98161609db` was built and
packaged as `D:/CodexWork/releases/wt-product-20261218-bc5fe8a` and ZIP.
The embedded source identity matches with `source_dirty=false`. Unified
Observe/Group CheckOnly passed; it reported zero known acquisition owners
and `device_opened=false`, without starting acquisition or changing input.

- ZIP SHA256: `316dda063ccda8a07ea9cd28f9875491aebc92e294ffc41d874876a5c1d9c86f`.
- EXE SHA256: `6aac6e78e10acdf12ce7ac88e30409af5036c7625479f13f78bd27f5dc85b21c`.

The package includes the tested effective-group ActualBarrel WE calculation
and retained-source identity/lease handling. Seven affected suites already
passed before this clean package; the packaging step rebuilt only the
product and did not repeat them. Group desired-barrel/pixel control remains
unavailable. The source is still collected only in explicit Observe/Group
mode. No dynamic positive group-source, screen alignment, hit or device
response acceptance is added by packaging.

The previous `be72d11` selected-source package is preserved as an incremental
rollback point. See its [package evidence](m4-selected-product-package.md)
and the [prediction composition evidence](m4-effective-group-prediction-tests.md).
