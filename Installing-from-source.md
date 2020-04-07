# Dependencies
sudo yum groupinstall "Development Tools"
sudod yum install pcre-devel openssl-devel

# Downloading from https://nginx.org/download/
wget https://nginx.org/download/nginx-1.14.2.tar.gz

# Unpacking
tar -xzvf nginx-1.14.2.tar.gz
# Configuring

./configure --sbin-path =/usr/bin/nginx --conf-path=/etc/nginx/nginx.conf --error-log-path=/var/log/nginx/error.log --http-log-path=/var/log/nginx/access.log --with-pcre --with-http_ssl_module 

# assamble & installing nginx
sudo make
sudo make install
