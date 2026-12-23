# Network Firewall Policy

<!-- markdownlint-disable MD036 -->

## Properties

*additional properties: false*

- **parent_id**: *string*
- **attachments**: *object*
  <br>*additional properties: false*
  - **`^[a-z0-9-]+$`**: *string*
- **name**: *string*
- **region**: *string*
- **ingress_rules**: *reference([ingress_rules](#refs-ingress_rules))*
- **egress_rules**: *reference([egress_rules](#refs-egress_rules))*
- **tag_bindings**: *object*
  <br>*additional properties: false*
  - **`^[a-zA-Z0-9_/-]+$`**: *string*

## Definitions

- **egress_rules**<a name="refs-egress_rules"></a>: *object*
  <br>*additional properties: false*
  - **`^[a-z0-9_-]+$`**: *reference([egress_rule](#refs-egress_rule))*
- **ingress_rules**<a name="refs-ingress_rules"></a>: *object*
  <br>*additional properties: false*
  - **`^[a-z0-9_-]+$`**: *reference([ingress_rule](#refs-ingress_rule))*
- **egress_rule**<a name="refs-egress_rule"></a>: *object*
  <br>*additional properties: false*
  - ⁺**priority**: *number*
  - **action**: *string*
    <br>*enum: ['allow', 'deny', 'goto_next', 'apply_security_profile_group']*
  - **description**: *string*
  - **disabled**: *boolean*
  - **enable_logging**: *boolean*
  - **security_profile_group**: *string*
  - **target_resources**: *array*
    - items: *string*
  - **target_service_accounts**: *array*
    - items: *string*
  - **target_tags**: *array*
    - items: *string*
  - **tls_inspect**: *boolean*
  - **match**: *object*
    <br>*additional properties: false*
    - **address_groups**: *array*
      - items: *string*
    - **fqdns**: *array*
      - items: *string*
    - **region_codes**: *array*
      - items: *string*
    - **threat_intelligences**: *array*
      - items: *string*
    - **network_context**: *string*
      <br>*enum: ['INTERNET', 'NON_INTERNET', 'UNSPECIFIED']*
    - **destination_ranges**: *array*
      - items: *string*
    - **source_ranges**: *array*
      - items: *string*
    - **source_tags**: *array*
      - items: *string*
    - **layer4_configs**: *array*
      - items: *object*
        <br>*additional properties: false*
        - **protocol**: *string*
        - **ports**: *array*
- **ingress_rule**<a name="refs-ingress_rule"></a>: *object*
  <br>*additional properties: false*
  - ⁺**priority**: *number*
  - **action**: *string*
    <br>*enum: ['allow', 'deny', 'goto_next', 'apply_security_profile_group']*
  - **description**: *string*
  - **disabled**: *boolean*
  - **enable_logging**: *boolean*
  - **security_profile_group**: *string*
  - **target_forwarding_rules**: *array*
    - items: *string*
  - **target_resources**: *array*
    - items: *string*
  - **target_service_accounts**: *array*
    - items: *string*
  - **target_tags**: *array*
    - items: *string*
  - **target_type**: *string*
    <br>*enum: ['INSTANCES', 'INTERNAL_MANAGED_LB']*
  - **tls_inspect**: *boolean*
  - **match**: *object*
    <br>*additional properties: false*
    - **address_groups**: *array*
      - items: *string*
    - **fqdns**: *array*
      - items: *string*
    - **region_codes**: *array*
      - items: *string*
    - **threat_intelligences**: *array*
      - items: *string*
    - **destination_ranges**: *array*
      - items: *string*
    - **network_context**: *string*
      <br>*enum: ['INTERNET', 'INTRA_VPC', 'NON_INTERNET', 'UNSPECIFIED', 'VPC_NETWORKS']*
    - **source_networks**: *array*
      - items: *string*
    - **source_ranges**: *array*
      - items: *string*
    - **source_tags**: *array*
      - items: *string*
    - **layer4_configs**: *array*
      - items: *object*
        <br>*additional properties: false*
        - **protocol**: *string*
        - **ports**: *array*
