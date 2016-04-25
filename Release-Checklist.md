# Pre-Testing

- On each OS
  - `git clone https://github.com/mfikes/planck`
  - `cd planck`
  - `script/clean && script/build && script/test-all`

# Releasing

- Update site (Setup and REPL pages) to reflect released version.
- Update version that gets printed for `-h`
  - Also update it in `int-test/script/int-tests`
  - `script/clean && script/build && script/test`
  - Commit and push to GitHub
- Make pre-release & tag in GitHub
- Update Homebrew formula version & hash in `Library/Formula/planck.rb`
  - `curl -L https://github.com/mfikes/planck/archive/1.x.tar.gz > file.dat`
  - `shasum -a 256 file.dat`
  - Just change the `url` and `sha256` near the top
  - Commit name is `planck 1.`_x_ and so is PR name
- Submit PR
- Wait for Homebrew PR to be merged
- Put released version on planck.fikesfarm.com
- Change pre-release to actual release on GitHub
- Announce (slack, ml, twitter)