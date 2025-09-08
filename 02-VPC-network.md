
# 02 VPC Network

## Comparison between VPC Network Connection Solutions

| Feature | VPC Peering | Transit Gateway (TGW) | PrivateLink (Interface Endpoint) | Direct Connect – Private VIF | Direct Connect – Public VIF | Direct Connect – Transit VIF |
|---------|-------------|----------------------|----------------------------------|------------------------------|-----------------------------|--------------------------|
| **Purpose** | Connect 2 VPCs directly | Hub to connect many VPCs & on-prem | Service-to-service private access | On-prem → VPC private resources | On-prem → AWS public services | On-prem → Many VPCs via TGW |
| **Traffic type** | Full bidirectional | Full bidirectional across many | One-way (consumer → service) | Private IP traffic | Public IP traffic | Private IP traffic |
| **Scale** | Small (point-to-point) | Large (1000s of VPCs) | Per-service, many consumers | 1 VPC per VIF | All AWS public services | Many VPCs via TGW |
| **Cross-account** | ✅ | ✅ | ✅ (designed for this) | ❌ (single account unless DXGW) | ❌ | ✅ (with DXGW + TGW) |
| **Cross-region** | ✅ (inter-region peering) | ✅ (multi-region TGW) | ✅ | ❌ (unless DXGW) | ✅ (global AWS public services) | ✅ |
| **Overlap in CIDR** | ❌ Not allowed | ❌ Not allowed | ✅ Allowed | ❌ Not allowed | ✅ (public IPs only) | ❌ Not allowed |
| **Routing control** | Route tables in both VPCs | Centralized TGW route tables | None (endpoint to service ENI only) | Via VGW or DXGW | Public AWS IP ranges | TGW route tables |
| **Security** | Full trust (all traffic allowed if routed) | Centralized control, segmentation possible | Service-specific, least privilege | Private, secure dedicated line | Private line, but to public AWS IPs | Same as TGW (centralized, segmented) |
| **Cost** | Low (data transfer) | Higher (per attachment + data) | Higher (per endpoint/hr + data) | Port + data transfer | Port + data transfer | Port + TGW data processing |
| **Best use case** | Simple 1:1 VPC comms | Large-scale multi-VPC + on-prem networks | Share/expose specific services securely | Extend on-prem → single VPC | On-prem → AWS public services (S3, DynamoDB, SNS) | On-prem → many VPCs in hub model |
