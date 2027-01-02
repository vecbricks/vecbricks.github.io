# vecbricks.github.io

Engineering notes from [Varka](https://github.com/vecbricks/varka), a research
fork of Apache Spark that compiles a whole projection into one vector loop and
runs it over Arrow columns, inside the JVM.

Each post is a build product, not a hand-edited page. The prose lives in the
Varka repository as Markdown, the figures are short Python scripts that render
themselves to SVG, and `dev/varka_post_page.py` turns the two into the page
published here. So a number in a post traces to a committed benchmark results
file, and a drawing traces to the script that drew it; neither can drift from
what the repository says.

    dev/varka_post_page.py sql/varka/plans/POST_MILESTONE_5.md \
      --out <this repo>/eight-rows-per-instruction \
      --og-image https://vecbricks.github.io/eight-rows-per-instruction/card.png

    dev/varka_post_page.py sql/varka/plans/POST_MILESTONE_6_SPARK.md \
      --out <this repo>/the-8000-byte-cliff \
      --og-image https://vecbricks.github.io/the-8000-byte-cliff/card.png

    dev/varka_post_page.py sql/varka/plans/POST_MILESTONE_6.md \
      --out <this repo>/under-8000-bytes-by-construction \
      --og-image https://vecbricks.github.io/under-8000-bytes-by-construction/card.png

    dev/varka_post_page.py sql/varka/plans/POST_MILESTONE_6_GIVEUPS.md \
      --out <this repo>/when-spark-stops-compiling-your-query \
      --og-image https://vecbricks.github.io/when-spark-stops-compiling-your-query/card.png

    dev/varka_post_page.py sql/varka/plans/m7/POST_CASE_WHEN_USERS.md \
      --out <this repo>/split-only-where-it-has-to-be \
      --og-image https://vecbricks.github.io/split-only-where-it-has-to-be/card.png

    dev/varka_post_page.py sql/varka/plans/m7/POST_BYTECODE.md \
      --out <this repo>/the-class-got-cheaper \
      --og-image https://vecbricks.github.io/the-class-got-cheaper/card.png

    dev/varka_post_page.py sql/varka/plans/m7/POST_TRAP_SUMS.md \
      --out <this repo>/why-a-warmed-kernel-can-still-allocate \
      --og-image https://vecbricks.github.io/why-a-warmed-kernel-can-still-allocate/card.png

    dev/varka_post_page.py sql/varka/plans/m7/POST_CODEGEN_NUMBERS.md \
      --out <this repo>/nine-numbers \
      --og-image https://vecbricks.github.io/nine-numbers/card.png

    dev/varka_post_page.py sql/varka/plans/m7/POST_COMPILES.md \
      --out <this repo>/how-spark-compiles-a-query \
      --og-image https://vecbricks.github.io/how-spark-compiles-a-query/card.png

    dev/varka_post_page.py sql/varka/plans/m7/POST_TWO_QUEUES.md \
      --out <this repo>/two-compilers-two-queues \
      --og-image https://vecbricks.github.io/two-compilers-two-queues/card.png

    dev/varka_post_page.py sql/varka/plans/m8/POST_MATH_HOST.md \
      --out <this repo>/your-sin-depends-on-your-jdk \
      --og-image https://vecbricks.github.io/your-sin-depends-on-your-jdk/card.png

    dev/varka_post_page.py sql/varka/plans/m8/POST_AVX512.md \
      --out <this repo>/eight-lanes-at-once \
      --og-image https://vecbricks.github.io/eight-lanes-at-once/card.png

    dev/varka_post_page.py sql/varka/plans/m8/POST_HAVERSINE.md \
      --out <this repo>/faster-spark-math-same-answers \
      --og-image https://vecbricks.github.io/faster-spark-math-same-answers/card.png

    dev/varka_post_page.py sql/varka/plans/m8/POST_EVERY_NUMBER.md \
      --out <this repo>/one-engine-every-number \
      --og-image https://vecbricks.github.io/one-engine-every-number/card.png

    dev/varka_post_page.py sql/varka/plans/m10/POST_PROVED_RULE.md \
      --out <this repo>/the-proof-was-right \
      --og-image https://vecbricks.github.io/the-proof-was-right/card.png

    dev/varka_post_page.py sql/varka/plans/m9/POST_TIMESTAMP_ZONE.md \
      --out <this repo>/the-hour-depends-on-where-you-ask \
      --og-image https://vecbricks.github.io/the-hour-depends-on-where-you-ask/card.png

    dev/varka_post_page.py sql/varka/plans/m9/POST_TIMESTAMP_NANOS.md \
      --out <this repo>/three-more-digits-two-numbers \
      --og-image https://vecbricks.github.io/three-more-digits-two-numbers/card.png

The post on vfdlibm 0.3.0 is built the same way from the vfdlibm repository, by its own
`docs/blog/page.py` (adapted from `dev/varka_post_page.py`):

    docs/blog/page.py --out <this repo>/strictmath-at-simd-speed \
      --og-image https://vecbricks.github.io/strictmath-at-simd-speed/card.png --card

The second vfdlibm post, from the same script:

    docs/blog/page.py --source strictmath-not-frozen/2026-11-even-strictmath-is-not-frozen.md \
      --out <this repo>/even-strictmath-is-not-frozen \
      --og-image https://vecbricks.github.io/even-strictmath-is-not-frozen/card.png \
      --card --card-figure pow-errors

The third vfdlibm post, from the same script (it refuses to build while a note for the owner stands):

    docs/blog/page.py --source stack-position/2026-11-same-machine-code-two-speeds.md \
      --out <this repo>/same-machine-code-two-speeds \
      --og-image https://vecbricks.github.io/same-machine-code-two-speeds/card.png \
      --card --card-figure frame-sweep

The vechrono post, from vfdlibm's script and vechrono's checkout:

    docs/blog/page.py --source <vechrono>/docs/blog/2027-01-java-time-at-simd-speed.md \
      --out <this repo>/java-time-at-simd-speed \
      --og-image https://vecbricks.github.io/java-time-at-simd-speed/card.png \
      --card --card-figure speed

(then, for each, `card.png` from `card.html` by chromium, as that script's docstring says).
