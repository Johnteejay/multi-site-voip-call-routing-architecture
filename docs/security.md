# Security

- Named admin accounts with strong passwords and two factor authentication where supported.
- Unique SIP credentials per endpoint, kept in a credential manager. Use placeholders such as `{{sip_username}}` and `{{trunk_host}}` in all documents. Never publish real credentials, provider account numbers, or private network addresses.
- Dialling permissions by user group, with international and premium rate routes restricted by default.
- Provider spend alerts and daily call detail review for unusual destinations.
- Management access restricted by VPN or IP allow list.
- Emergency calling location information maintained per physical site and reviewed whenever a site moves.
- Call recordings and call detail records under role based access with defined retention.
