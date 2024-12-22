* Download and extract the source code or type in the terminal:

      git clone https://github.com/artemvlas/qmicroz

* If you are on Arch Linux (or similar), you can simply use the script: 'scripts/make_install.sh'
* Or do it yourself:

      mkdir build
      cd build
      cmake .. -DCMAKE_BUILD_TYPE=Release
      make -j$(nproc)
      sudo make install _(optional)_