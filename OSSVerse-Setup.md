This guide details the steps to set up an instance of OSSVerse marketplace that includes the below key components.
* Marketplace UI
* Buyer App
* BAP Protocol
* Beckn Gateway
* Beckn Registry
* BPP Network
* BPP Client
* OASP Seller App
* OASP Seller UI
 
### Prerequisites:
1. Docker
2. Node.js and npm (or yarn)


### Beckn Network Setup
Use Beckn-ONIX to set up the key network components like Beckn Gateway, Beckn Registry, Seller Side Protocol (Beckn Provider Platform)
<br>git clone https://github.com/beckn/beckn-onix
<br>Use code with caution. Follow the user manual within the repository for local installation instructions.

> ****Important Notes:****
* Public Key Consistency: Ensure the public key generated during BAP and BPP setup is consistent across the BAP, BPP configuration files, and the registry. This prevents unauthorized access errors (401). You can find the public key in the BAP configuration file.
 
    docker exec -it bap-client /bin/sh
    cd config
    vi default.yml  # Public key is located here
 
* Webhook URL: The BPP server only accepts the base URL of the seller app. Beckn-ONIX doesn't handle routing. Therefore the seller app needs a handler to route API requests based on the action specified in the request. For example, route search requests to the seller app's search API and select requests to the seller app's select API.
* Container Restart: Any changes to the protocol server or registry require restarting their respective containers.
 
#### Buyer App
BIAP BAP Client Configuration (application.yml):
<br>Protocol Service URL: Set protocol_service.url to the appropriate machine IP and port (usually 9002):
YAML
 
protocol_service:
  url: <machine_ip>:9002
 
Use code with caution.
 
BAP URI:
 
Update context.bap_uri:
YAML
 
context:
  bap_uri: <machine_ip>:9002/protocol/v1
 
Use code with caution.
 
Start the Application:
Bash
 
./gradlew bootrun
 
Use code with caution.
 
### BAP Protocol Server Configuration (application.yml):
 
BAP URI:
 
Ensure context.bap_uri points to the protocol layer's endpoint:
YAML
 
context:
  bap_uri: <machine_ip>:9002/protocol/v1
 
Use code with caution.
 
### Beckn Registry Configuration:
 
    Login to the registry container and navigate to network_participants -> bap.
    Update the bap-protocol-server URL.
    Restart the registry container:
 
Bash
 
docker restart <registry-container-name>
 
Use code with caution.
 
### Beckn Gateway Restart:
 
Restart the Gateway container:
Bash
 
docker restart <gateway-container-name>
 
Use code with caution.
 
### OASP Seller App
 
Start the seller app using docker-compose:
Bash
 
docker-compose up --build
 
Use code with caution.
 
Running Locally:
 
To run everything locally, create a Docker network in your docker-compose.yml file and ensure all containers are part of the network.
 
### BPP Client
 
    Access the BPP client container:
 
Bash
 
docker exec -it bpp-client /bin/sh
 
Use code with caution.
 
    Update the Webhook URL in config/default.yml to point to the seller app's IP.
 
### OSSVerse Marketplace Storefront UI 
 
<br>UI Configuration:
 
Update the middleware configuration URL in packages/theme/middleware.config.js:
JavaScript
 
beckn: {
  configuration: {
    api: {
      url: '<bap-client-url>:9001/client'
    }
  }
}
 
Use code with caution.
 
Firebase Authentication Setup:
 
    Enable Firebase Authentication and Google sign-in in the Firebase console.
    Update the Firebase configuration in nuxt.config.js and firebase-auth-sw.js with your project's details.
 
<br>Starting the UI
 
    Install Node.js version 14.18.1 and run nvm install v14.18.1.
    Install dependencies: yarn install.
    Build the UI: yarn build.
    Start the development server: yarn dev.
GitHub - beckn/beckn-onix: beckn onix
beckn onix. Contribute to beckn/beckn-onix development by creating an account on GitHub.
 
lets review and refine before publishing
