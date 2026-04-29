/*
 * Click nbfs://nbhost/SystemFileSystem/Templates/Licenses/license-default.txt to change this license
 */

package portret.studio.clientappportretstudio;

/**
 *
 * @author Doru
 */
public class ClientAppPortretStudio {

    public static void main(String[] args) {
    
       Client client1 = new Client ("Pandichi Sorin", "Nunta");
       Client client2 = new Client ("Amduramin Melisa", "Nunta");
       client1.finished();
       System.out.println(client1.name + " " + client1.eventtype + " " + client1.status);
       System.out.println(client2.name + " " + client2.eventtype + " " + client2.status);
        
    }
}
