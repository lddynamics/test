  <script src="https://cdn.fedapay.com/checkout.js?v=1.1.7"></script>
<script>
const TARIF_ID = "6974a10be6b1e78a758fec93"; // fourni par ta plateforme
const API_BASE = "http://localhost:5000";

FedaPay.init('#payBtn', {
    public_key: "pk_sandbox_MzRYR_dNY8mLjA8BKJHxaV0I",
    transaction: {
        description: "Ticket WiFi",
        amount: 100,
        currency: "XOF"
    },
    onComplete: async (response) => {
        if (response.transaction.status === "approved") {

            const res = await fetch(`${API_BASE}/api/tickets/pay/6973eb8613e4fda301f67b71`, {
                method: "POST",
                headers: {
                    "Content-Type": "application/json"
                },
                body: JSON.stringify({
                    tarifId: TARIF_ID,
                    FedapaytransactionId: response.transaction.id
                })
            });

            if (!res.ok) {
                alert("Erreur lors de la génération du ticket");
                return;
            }

            const ticket = await res.json();

            showTicket(ticket.username, ticket.password);
        }
    }
});

function showTicket(username, password) {
    alert(
        "🎫 Ticket WiFi\n\n" +
        "Utilisateur: " + username + "\n" +
        "Mot de passe: " + password
    );
}
</script>
