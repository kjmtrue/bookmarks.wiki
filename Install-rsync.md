# Install
`yum install rsync`

# Download
`rsync -chavzP --stats root@ip:/domain/public_html/public/uploads /domain/public_html/public`

# Upload
`rsync -azvhPe ssh --delete /domain/public_html/public/ root@ip:/domain/public_html/public/`