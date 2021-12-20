server {
    listen 80;
    listen [::]:80;
    server_name supporting-cast.tk;

    location / {
        include proxy_params;
        proxy_pass http://unix:/home/pi/supporting_cast/supporting_cast.sock;
    }
}
