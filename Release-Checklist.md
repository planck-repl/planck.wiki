# Pre-Testing

- On each OS
  - `git clone https://github.com/mfikes/planck`
  - `cd planck`
  - `script/clean && script/build && script/test`
- Then use Homebrew to install copy built from HEAD and to the same (this ensures released version can run its own scripts)
  - `brew remove planck`
  - `brew install --HEAD planck`
  - `script/clean && script/build && script/test`
  - `brew remove planck`
  - `brew install planck`

# Releasing

- Update version that gets printed for `-h`
  - Also update it in `int-test/script/int-tests`
  - `script/clean && script/build && script/test`
  - Commit and push to GitHub
- Make pre-release & tag in GitHub
- Update Homebrew formula version & hash
  - `curl -L https://github.com/mfikes/planck/archive/1.x.tar.gz > file.dat`
  - `shasum -a 256 file.dat`
  - Just change the `url` and `sha256` near the top
  - Commit name is `planck 1.`_x_ and so is PR name
- Then use Homebrew to do the install test step
  - Copy the revised formula into `brew edit planck`
  - `brew install planck`
  - `brew test planck`
  - Do this on each OS
- Submit PR
- Wait for Homebrew PR to be merged
- Put released version on planck.fikesfarm.com
- Change pre-release to actual release on GitHub
- Announce (slack, ml, twitter)