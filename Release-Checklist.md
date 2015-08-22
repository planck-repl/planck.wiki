# Pre-Testing

- On each OS
  - `script/clean && script/build && script/test`
- Then use Homebrew to install copy built from HEAD and to the same (this ensures released version can run its own scripts)
  - `brew remove planck`
  - `brew install --HEAD planck`
  - `script/clean && script/build && script/test`
  - `brew remove planck`
  - `brew install planck`
- Then use Homebrew to do the install test step

# Releasing

- Upgrade version that gets printed for `-h`
  - `script/clean`
  - `script/build`
  - `script/test`
  - `script/certify`
  - Commit and push to GitHub
- Make pre-release & tag in GitHub
- Update Homebrew formula version & hash and submit PR
  - `curl -L https://github.com/mfikes/planck/archive/1.x.tar.gz > file.dat`
  - `shasum -a 256 file.dat`
  - Just change the `url` and `sha256` near the top
  - Commit name is `planck 1.`_x_ and so is PR name
- Wait for Homebrew PR to be merged
- Put released version on planck.fikesfarm.com
- Change pre-release to actual release on GitHub
- Announce (slack, ml, twitter)