licenses(["notice"])  # Apache License 2.0

java_library(
    name = "r8",
    srcs = glob([
        "src/main/**/*.java",
    ]),
    javacopts = [
        "-source 8",
        "-target 8",
        "-Xep:MissingCasesInEnumSwitch:WARN",
        "-Xep:SelfEquals:WARN",
    ],
    visibility = ["//tools/base/build-system/builder:__subpackages__"],
    deps = [
        "//tools/base/third_party:com.google.guava_guava",
        "//tools/base/third_party:com.googlecode.json-simple_json-simple",
        "//tools/base/third_party:it.unimi.dsi_fastutil",
        "//tools/base/third_party:net.sf.jopt-simple_jopt-simple",
        "//tools/base/third_party:org.apache.commons_commons-compress",
        "//tools/base/third_party:org.ow2.asm_asm",
        "//tools/base/third_party:org.ow2.asm_asm-commons",
        "//tools/base/third_party:org.ow2.asm_asm-tree",
        "//tools/base/third_party:org.ow2.asm_asm-util",
    ],
)
