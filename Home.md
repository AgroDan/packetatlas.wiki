PacketAtlas is a network monitor whose UI is a 16-bit isometric city. Every service you monitor is a building; the streets around it fill with cars in proportion to its traffic.

- **Targets** (buildings) are declared in YAML, or found by opt-in **discovery** of Docker Compose services and Kubernetes workloads, and grouped into **neighborhoods**.
- **Environments**: the land around the city can be `suburban`, `mountains`, `islands`, `desert` or `winter`.
- **Inside and outside**: services outside your Docker host or cluster sit apart from the city, beyond a border that depends on the environment: a river, a mountain range, open sea, a canyon or a frozen river.
- **Cars**: inbound cars (rx) drive in and pull into the building; outbound cars (tx) pull out and drive off. Most trips are local, and some come in from or leave toward the edge of the map ("the internet"). Busy services get queues.
- **Kubernetes / Docker buildings** get one floor per pod / container; lit windows are ready ones. Unless you choose a building, each gets one of five styles picked from its id, so the city looks mixed and stays the same between reloads: offices, brick apartment blocks with water towers, pitched-roof houses (they turn into apartments past three floors), art-deco towers with a setback and spire, and modern blocks with solar, garden or helipad roofs.
- **Landmarks**: mark important services, such as a firewall or a NAS, and they become big, ornate buildings that each take a whole block: a skyscraper, twin towers, a domed capitol, a neon pylon, a castle or a terraced arcology.
- **Status**: a green, amber, red or brown map pin, plus:
  - **degraded** → a construction site: unfinished top floors as bare steel frame, scaffolding, a tower crane with a moving hook, traffic cones and an amber flasher
  - **down** → on fire: scorched walls, flames from the roof and windows, smoke and embers, and a fire engine out front with flashing lights spraying the roof
  - **abandoned** (down, but marked as off on purpose) → boarded up and overgrown, behind a torn fence with a keep-out sign; every building falls apart in its own way (see [[Abandoned services|Abandoned-Services]])
  - **unknown** (not checked yet, or the check itself failed) → greyed out with dark windows

## Pages

- **Getting started:** [[Installation]]: run it as a binary, in a Docker container, in Docker Compose or in Kubernetes.
- **Building the map:** [[Checks]] · [[Neighborhoods]] · [[Inside and outside|Inside-and-Outside]] · [[Environments]] · [[Landmarks]] · [[Abandoned services|Abandoned-Services]] · [[Discovery]] · [[Traffic]]
- **Configuration and access:** [[Configuration]] · [[Docker access|Docker-Access]] · [[Kubernetes access|Kubernetes-Access]] · [[Agents and a hub|Agents-and-Hub]] · [[Helm chart|Helm-Chart]]
- **Using it:** [[Command line and UI|Command-Line-and-UI]] · [[Troubleshooting]]
- **Contributing:** [[Development]]
