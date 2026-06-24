desired frame per time = 1000 ms / 60 (required fps) = 16.6ms
#Unity

TO RUN FAST LOCALLY WITHOUT DOCKER: ==npx serve -s your-build-folder==
### Publishing Settings

Compression format: Brotli (The docker container should be configured to handle this compression)

initial memory size: 256MB

### Build Settings

Code Optimization = Disk Size

### Player ⇒ Other Settings

Texture Compression Format = DXT

### Dockerfile

`FROM fholzer/nginx-brotli:latest`
`COPY ./html /usr/share/nginx/html`
`COPY nginx.conf /etc/nginx/conf.d/default.conf`
`EXPOSE 80`
`CMD ["nginx", "-g", "daemon off;"]`

### Miscellaneous

Bake Occulusion Culling (only improves fps not intial load time)
