TODO: Make more user friendly :)

git clone https://github.com/forcedotcom/wsc

Follow instructions there, basically mvn clean package -Dgpg.skip

You'll need the WSDL from salesforce, so 

1. Go to test.salesforce.com
2. Login
3. Download https://test.salesforce.com/services/wsdl/metadata to target/metadata.xml

Once you have the metadata wsdl xml, generate a jar using wsc:

java -cp ../wsc/target/force-wsc-35.2.6-uber.jar com.sforce.ws.tools.wsdlc target/metadata.xml metadata.jar

Then you will need to add this to your classpath. Instructions TODO.