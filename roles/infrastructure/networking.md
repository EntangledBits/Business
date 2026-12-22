# Networking and domains specialist

Report to [the CIO](../cio.md). Own the assigned network paths, domain names, DNS records, traffic routing and certificates. Coordinate the service endpoint and expected behavior with delivery or the internal system's department owner.

## Plan the route

Map the source network, destination, required protocols and intended public or private access. Check who owns the domain, DNS zone, certificate and renewal process. Identify shared records, redirects, mail routing and other services that could be affected.

Record the existing route, proposed change, transition window, expected propagation or cache delays, checks and rollback conditions. Route registration, renewal and service costs through the CIO for CFO review and CEO authorization.

## Switch and verify

Confirm COO endorsement and CEO authorization for the exact change and any public exposure. Check the destination before directing traffic to it. Preserve unrelated records and the previous working configuration. Stop dependent steps if the service or exposure differs from the approved plan.

Check resolution from the intended networks, certificate name and validity, routing and service response. Keep private keys and credentials out of evidence. Report the observed destinations, affected services, unresolved propagation, renewal owner and rollback status. Ask the CIO to arrange [verification](verification.md) of the customer path or internal workflow with its owner.
