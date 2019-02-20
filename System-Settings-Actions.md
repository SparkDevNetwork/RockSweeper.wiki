# Configure For Localhost SMTP

When doing development, it is often useful to have e-mail delivery work to a testing SMTP server. For example, [smtp4dev](https://github.com/rnwood/smtp4dev) will accept e-mail delivery in but just hold onto it so you can view it later and see if the e-mail is correct. Sometimes your sandbox server might be configured the same way. This action re-configures the E-Mail delivery system to use the SMTP Transport and then configures the transport to use `localhost` as the host to deliver to.

This action can safely be used alongside the `Disable Communication Transports` and `Reset Communication Transports` actions as it will always run after they have run.

# Disable Authentication Services

You may have your Rock instance configured to use non-local password authentication providers (such as Active Directory or others). This action will disable any non-local authentication providers, that is everything except `Database` and `PIN`. For example, this would disable Facebook login. Which might be useful to make sure that your sandbox server doesn't accidentally start talking to Facebook and possibly making changes.

# Disable Background Check Providers



# Disable Communication Transports


# Disable External Authentication Services

You may have your Rock instance configured to use external password authentication providers (such as Facebook or others) that are outside of your control. This action will disable any external authentication providers, that is everything except `Database`, `Active Directory`, and `PIN`. For example, this would disable Facebook login. Which might be useful to make sure that your sandbox server doesn't accidentally start talking to Facebook and possibly making changes.

# Disable External Storage Providers


# Disable Financial Gateways


# Disable Location Services


# Disable Phone Systems


# Disable Signature Document Providers


# Reset Authentication Services


# Reset Background Check Providers


# Reset Communication Transports


# Reset External Authentication Services


# Reset External Storage Providers


# Reset Financial Gateways


# Reset Google API Keys


# Reset Location Services


# Reset Phone Systems


# Reset Signature Document Providers


# Sanitize Application Roots
