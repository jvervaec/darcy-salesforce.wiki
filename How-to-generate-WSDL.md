TODO: Make more user friendly :)

git clone https://github.com/forcedotcom/wsc
Follow instructions there, basically mvn clean package -Dgpg.skip

You'll need the WSDL from salesforce, so go to test.salesforce.com
Login
Download https://test.salesforce.com/services/wsdl/metadata to target/metadata.xml
java -cp ../wsc/target/force-wsc-35.2.6-uber.jar com.sforce.ws.tools.wsdlc target/metadata.xml metadata.jar