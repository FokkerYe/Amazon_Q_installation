# Amazon_Q_installation
amazon Q intstall


# Installing CodeWhisperer Desktop on Linux

Follow these steps to download and install the latest CodeWhisperer Desktop release:
# Download the latest release

```bash

curl --proto '=https' --tlsv1.2 -sSf https://desktop-release.codewhisperer.us-east-1.amazonaws.com/latest/q-x86_64-linux-musl.zip -o q.zip
```
# Unzip the downloaded file
```

unzip q.zip
```
# Change directory to the unzipped folder
```
cd q
```
# Make the installer executable
```
chmod +x install.sh
```
# Run the installer
```
./install.sh
```
Ref link = https://lepczynski.it/en/aws_en/how-to-install-amazon-q-developer-cli-on-windows-wsl/

