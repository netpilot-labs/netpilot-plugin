# NetPilot for Claude

NetPilot is an AI network lab. Ask Claude for a lab in plain English and it designs, builds and validates a real multi-vendor network in your private NetPilot lab VM, a cloud VM running real network operating systems with containerlab. It also builds Cisco Packet Tracer files with no VM at all.

This plugin is the NetPilot connector plus one skill, `netpilot`, that teaches Claude the lab workflow: check the lab VM, read the device guide, design the topology, save the configs, deploy, and verify from the device CLI.

## What you can ask for

- A multi-vendor lab: "Build a VXLAN EVPN lab on Nokia SR Linux, two leaves and a spine, and show me the type 2 and type 5 routes."
- A protocol to try on devices: "Set up three FRR routers running OSPF and show what the routing tables do when I raise the cost of one link."
- A change or migration rehearsal: apply a route-map, ACL or BGP policy change in the lab first and keep the before and after output.
- A fault to reproduce, a design to prove, a vendor CLI to learn (Junos, Arista EOS, SR Linux, SONiC, RouterOS, PAN-OS, FortiOS, NX-OS, IOS XR).
- A Packet Tracer file: "Make a CCNA practice lab as a Packet Tracer file: a router, two switches and a PC on VLAN 10."

## What it runs and sends

The plugin holds no code. It adds one remote MCP server, `https://agent.netpilot.io/mcp`, that you sign in to with your NetPilot account (OAuth), and the `netpilot` skill text. Every tool call runs on NetPilot's own servers and acts only on your own account's lab VM and saved designs, never on production devices. Claude sends NetPilot the tool arguments it chooses (topology designs, device configs, CLI commands), and NetPilot stores no chat content. Claude starts and stops the lab VM only through the `start_vm` and `stop_vm` tools, and the VM stops itself when idle.

## Install

In Claude, open Customize, then Plugins, and add NetPilot. On first use Claude asks you to connect NetPilot and sign in. You can sign up at https://app.netpilot.io.

## Links

- Documentation: https://www.netpilot.io/docs/agent-route
- Supported devices: https://www.netpilot.io/supported-devices
- Support: https://www.netpilot.io/support
- Privacy: https://www.netpilot.io/privacy
- Terms: https://www.netpilot.io/terms
