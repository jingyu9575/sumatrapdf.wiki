```yml
version: 1.0.{build}
skip_non_tags: true
image: Visual Studio 2017
install:
- ps: sed -i '0,/#define/!b;//a\#define DISABLE_DOCUMENT_RESTRICTIONS' src/utils/BaseUtil.h
build_script:
- cmd: scripts\appveyor-build.bat && ren rel64\* ??????????????64.*
test: off
artifacts:
- path: rel\SumatraPDF.exe
- path: rel\Installer.exe
- path: rel\SumatraPDF.pdb.lzsa
- path: rel64\SumatraPDF64.exe
- path: rel64\Installer64.exe
- path: rel64\SumatraPDF64.pdb.lzsa
deploy:
- provider: GitHub
  auth_token:
    secure: _
```