This program will take input from an http get and write it to a file.

## run# git clone https://github.com/polinchw/camel-file-writer.git
## run# mvn clean install
## run# copy the project's war file into tomcat's webapp directory
## run# test it by placing this in your browser:
http://localhost:8080/camel-file-writer/camel/hello?name=bill

A file in the 'outdir' directory under the tomcat home directory should be created with the text 'bill' in it.


