import com.ibm.mq.MQEnvironment;
import com.ibm.mq.MQException;
import com.ibm.mq.MQQueueManager;
import com.ibm.mq.constants.CMQC;
import com.ibm.mq.headers.pcf.PCFMessage;
import com.ibm.mq.headers.pcf.PCFMessageAgent;

public class IbmMqTlsVersionCheck {

    public static void main(String[] args) throws Exception {
        // ---- Connection details ----
        String host = "mq.example.com";
        int port = 1414;
        String channel = "APP.SVRCONN";
        String queueManager = "QM1";
        String user = "appuser";
        String password = "secret";

        // ---- TLS details ----
        // Must match the channel's SSLCIPH/compatible cipher mapping
        String cipherSuite = "TLS_RSA_WITH_AES_256_CBC_SHA256";

        // Truststore containing signer/CA certificate for the MQ server certificate
        System.setProperty("javax.net.ssl.trustStore", "/opt/app/certs/truststore.jks");
        System.setProperty("javax.net.ssl.trustStorePassword", "changeit");

        // If the channel requires mutual TLS, also set keystore:
        // System.setProperty("javax.net.ssl.keyStore", "/opt/app/certs/keystore.jks");
        // System.setProperty("javax.net.ssl.keyStorePassword", "changeit");

        MQQueueManager qmgr = null;
        PCFMessageAgent agent = null;

        try {
            // ---- Base MQ client connection configuration ----
            MQEnvironment.hostname = host;
            MQEnvironment.port = port;
            MQEnvironment.channel = channel;
            MQEnvironment.userID = user;
            MQEnvironment.password = password;
            MQEnvironment.sslCipherSuite = cipherSuite;

            // Connect over client transport (TLS is used because sslCipherSuite is set
            // and the JSSE truststore/keystore are configured).
            qmgr = new MQQueueManager(queueManager);

            // PCFMessageAgent maintains a connection and can send PCF requests
            agent = new PCFMessageAgent(qmgr);

            // Inquire queue manager
            PCFMessage request = new PCFMessage(CMQC.MQCMD_INQUIRE_Q_MGR);
            PCFMessage[] responses = agent.send(request);

            if (responses == null || responses.length == 0) {
                throw new IllegalStateException("No response received for MQCMD_INQUIRE_Q_MGR");
            }

            PCFMessage response = responses[0];

            String rawVersion = response.getStringParameterValue(CMQC.MQCA_VERSION).trim();
            int commandLevel = response.getIntParameterValue(CMQC.MQIA_COMMAND_LEVEL);

            System.out.println("Connected successfully to queue manager: " + queueManager);
            System.out.println("Remote MQ version (raw): " + rawVersion);
            System.out.println("Remote MQ version (parsed): " + parseMqVersion(rawVersion));
            System.out.println("Remote MQ command level: " + commandLevel);

        } catch (MQException e) {
            System.err.println("MQ error. CompletionCode=" + e.completionCode
                    + ", ReasonCode=" + e.reasonCode);
            throw e;
        } finally {
            if (agent != null) {
                try { agent.disconnect(); } catch (Exception ignored) {}
            }
            if (qmgr != null) {
                try { qmgr.disconnect(); } catch (Exception ignored) {}
            }
        }
    }

    private static String parseMqVersion(String v) {
        if (v == null || v.length() != 8) {
            return "unknown (" + v + ")";
        }
        // VVRRMMFF => version.release.maintenance.fix
        return Integer.parseInt(v.substring(0, 2)) + "."
             + Integer.parseInt(v.substring(2, 4)) + "."
             + Integer.parseInt(v.substring(4, 6)) + "."
             + Integer.parseInt(v.substring(6, 8));
    }
}
