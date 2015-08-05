Welcome to the RTC_DEV wiki!

1,Ubuntu l2tp GreenVPN connection
http://www.cnblogs.com/cerxp/archive/2012/07/07/2580336.html
user:993831628@qq.com

2,Getting the code

   1,Install Prerequisite software
      A script is provided for Ubuntu, which is available after your first gclient sync:
          ./build/install-build-deps.sh

       Pulse Audio is missing from the script. On Ubuntu, this is provided by the libpulse-dev package.

     Although the install-build-deps.sh script is the recommended method, it will install much more than you  need. Here is a (hopefully complete) minimal list of packages to install (sudo apt-get install...):
     g++ (>= 4.2)
     python (>= 2.4)
     libnss3-dev >= 3.12
     libasound2-dev
     libpulse-dev
     libjpeg62-dev
     libxv-dev
     libgtk2.0-dev
     libexpat1-dev

     For 32-bit builds on a 64-bit system:
     lib32asound2-dev
     ia32-libs
      http://www.webrtc.org/native-code/development/prerequisite-sw
   2,Set the path to your Java OpenJDK 7 dir if you're not using the Ubuntu default:
      export JAVA_HOME=<location of OpenJDK 7>
   3,Set the target OS in your environment:
      export GYP_DEFINES="OS=android"
   4,Create a working directory, enter it, and run:
      .gclien
            solutions = [
              {
                  "managed": False,
                  "name": "src",
                  "url": "https://chromium.googlesource.com/external/webrtc.git",
                  "custom_deps": {},
                  "deps_file": "DEPS",
                  "safesync_url": "",
             },
              ]
            target_os = ["android", "unix"]
~                                                                                             
~          
      fetch webrtc_android
3,build
   1,build/android/envsetup.sh(in /src) to export webrtc sdk/ndk
   2,ninja -C out/Debug 
   3,Check which tests are available (see the output for the --suite flag):
      install psutil https://github.com/giampaolo/psutil/blob/master/INSTALL.rst
      webrtc/build/android/test_runner.py gtest --help
   4,Run a test on your device:
      webrtc/build/android/test_runner.py gtest -s modules_unittests