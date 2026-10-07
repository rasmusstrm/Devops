# CI pipeline

## What the scripts do
build.sh checks the shell scripts with ShellCheck, verifies that required repository files exist, and confirms that the build checks pass.

test.sh verifies that required files exist, that build.sh is executable, and that README.md contains a heading.

## The failure the pipeline caught
What I broke on purpose, and what the pipeline said. A link to the red run is enough.