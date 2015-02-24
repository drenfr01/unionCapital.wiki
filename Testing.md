Here are the test setup scripts for use on Codeship:

Setup script:
```
cd ~/src/github.com/drenfr01/unionCapital/tests
chmod +x codeship_setup_script.sh
./codeship_setup_script.sh
```

Test script:
```
cd ~/src/github.com/drenfr01/unionCapital/tests
chmod +x codeship_test_script.sh
cd ../
./tests/codeship_test_script.sh
```