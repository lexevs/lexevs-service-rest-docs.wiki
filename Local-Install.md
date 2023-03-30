Repository: https://github.com/lexevs/lexevs-service-rest-docs

 

# Install CTS2 API Documentation local PC

 

Note: I already have the following installed 

node.js v16.11.1 

npm 8.0.0 

Redis install is NOT required 

 

Clone the repository and cd to it: 

git clone https://github.com/cts2/lexevs-service-rest-docs  

cd lexevs-service-rest-docs


Install the necessary components (based on the package.json file) 

npm install 

 

Start the server 2 ways 

npm start 

Nohup npm start & 

 

Go to the URL for the docs 

http://localhost:3000/  

Update the port, if needed (restart required) 

lexevs-service-rest-docs/config.json 

Defines port to run on  (3000 by default) 


# Local test install on Dev VM -

Install node version manager 

[https://github.com/nvm-sh/nvm](https://mcas-proxyweb.mcas.ms/certificate-checker?login=false&originalUrl=https%3A%2F%2Fgithub.com.mcas.ms%2Fnvm-sh%2Fnvm%3FMcasTsid%3D15600&McasCSRF=67cc0fb6057f83a04364e49b0b069b06ef6c3333f2f02800255596f14d010687)  

curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash 

export NVM_DIR="$HOME/.nvm" 

[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm 

[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion 

nvm install 16  // installs node and npm 

Node v16.13.2 

Npm 8.1.2 

<Followed the directions above>
