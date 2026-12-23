# Semantic versioning

A version has three parts, **MAJOR.MINOR.PATCH**: breaking change, new compatible feature, compatible fix.

In Cargo, `"1.4"` allows 1.4.0 up to but not including 2.0.0. For 0.x versions the second number acts as the major one: `"0.4"` doesn't allow 0.5.

Removing a public function or adding a public enum variant is breaking, unless the enum is `#[non_exhaustive]`. `cargo semver-checks` helps to find this.
