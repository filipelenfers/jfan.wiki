# Trainning a Network

1. Download the jfan-console.jar from [here](http://sourceforge.net/projects/jfan2/files/jfan-console.jar/download).

2. Run it:
> java -jar jfan-console.jar -t /home/filipe.lenfers/xor.txt -s /home/filipe.lenfers/xor.txt -l /home/xor.txt -o /home/filipe.lenfers

The results will be in /home/filipe.lenfers folder.

3.The parameters are:
* "-t": complete path to training set file
* "-s": complete path to test set file
* "-l": complete path to validation set file
* "-o": complete path to the directory where the results will be writen
* "-p": file separador, the default is ";"
* "-r": radius for the FAN network, the default is 6
* "-u": support number for the FAN network, the default is 100
* "-e": number of epochs to train, the default is 1000