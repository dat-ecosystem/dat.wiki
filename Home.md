Random notes:

## Building dat on windows XP

(doesn't apply to pre-build binaries)

- install http://xdissent.github.io/ievms/ (I used `curl -s https://raw.github.com/xdissent/ievms/master/ievms.sh | env IEVMS_VERSIONS="7" bash`)
- in the new VM install nodejs and the gyp dependencies: https://github.com/TooTallNate/node-gyp#installation
  - visual studio express
  - python 2.x
  - git for windows
- use the 'git shell' instead of CMD.exe

now compiling leveldown should work