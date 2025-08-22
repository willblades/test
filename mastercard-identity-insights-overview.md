# Mastercard Identity Insights For Transactions API - User Guide

## Overview

The Mastercard Identity Insights For Transactions API is a fraud prevention service that provides transaction, device, and identity risk scores to help merchants and acquirers make informed pre-authorization and pre-authentication decisions. This API leverages global network data to identify fraudulent transactions early and improve risk models.

**Version:** 0.2.3  
**API Type:** REST API (OAS 3.0.3)

## Environment Domains

### Sandbox/Testing
- Global: `https://sandbox.idv.mastercard.com/identity/transactions`
- Europe: `https://sandbox.idv.mastercard.eu/identity/transactions`
- Asia: `https://sandbox.idv.mastercard.asia/identity/transactions`

### Production
- Global: `https://idv.mastercard.com/identity/transactions`
- Europe: `https://idv.mastercard.eu/identity/transactions`
- Asia: `https://idv.mastercard.asia/identity/transactions`

## Key Stakeholders

### Primary Users
- **Merchants** - E-commerce and retail businesses processing transactions
- **Acquirers** - Financial institutions that process credit/debit card payments
- **Payment Processors** - Third-party companies handling payment processing
- **Risk Management Teams** - Personnel responsible for fraud prevention

### Data Subjects
- **Cardholders** - End customers making purchases
- **Device Users** - Individuals using devices for transactions

## API Functionality

### Primary Endpoint
**POST /transactions** - Provides transaction, device, and identity risk scores

### Response Types
1. **Individual Insights** - Personal identity and contact information analysis
2. **Device Insights** - Device fingerprinting and behavioral analysis

## Request Parameters

### Required Transaction Data

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| `purchaseDate` | string | Transaction timestamp (YYYYMMDDHHMMSS) | "20220721173228" |
| `purchaseAmount` | string | Amount in currency's basic unit | "12345" (for $123.45) |
| `purchaseCurrencyExponent` | string | Currency decimal places | "2" |
| `purchaseCurrency` | string | ISO-4217 currency code | "840" (USD) |
| `merchantName` | string | Business name | "Acme Inc" |
| `merchantCountryCode` | string | ISO-3166 country code | "840" (USA) |
| `mcc` | string | Merchant Category Code | "0742" |

### Device Information (Required for Device Insights)

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| `ipAddress` | string | IPv4/IPv6 address | "198.51.100.42" |
| `userAgent` | string | Browser/device identifier | "Mozilla/5.0..." |
| `timeZone` | string | UTC offset in minutes | "600" |
| `screenResolution` | string | Display dimensions | "1024x820" |
| `language` | string | BCP-47 language code | "zh-TW" |
| `colorDepth` | integer | Screen color depth | 24 |
| `model` | string | Device model | "iPhone" |
| `majorOsVersion` | integer | OS major version | 12 |
| `minorOsVersion` | integer | OS minor version | 0 |

### Optional Identity Data

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| `cardHolderName` | string | Full name | "Waidong L Syrws" |
| `secondaryName` | string | Alternative name | "Waidong L Syrws" |
| `primaryEmail` | string | Primary email address | "john@mastercard.com" |
| `secondaryEmail` | string | Secondary email address | "ted@mastercard.com" |
| `mobilePhone` | PhoneDetails | Mobile phone information | {"cc":"1","subscriber":"3143978691"} |
| `homePhone` | PhoneDetails | Home phone information | {"cc":"1","subscriber":"3143978691"} |
| `workPhone` | PhoneDetails | Work phone information | {"cc":"1","subscriber":"3143978691"} |
| `billingAddress` | Address | Billing address details | - |
| `shippingAddress` | Address | Shipping address details | - |

### Business Data

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| `endCustomerRefId` | string | Customer reference ID | "45342" |
| `acquirerMerchantId` | string | Acquirer-assigned merchant ID | "ACME" |
| `acquirerBin` | string | Acquirer Bank Identification Number | "444444" |
| `accountDetails` | AccountDetails | Account information | - |

## Response Structure

### Device Insights
- **Temporal Data**: First seen, last seen dates and day counts
- **Device Information**: Type, country, carrier, location, browser, platform
- **Risk Scoring**: Insight factor, risk factor, trust factor (1-10 scale)
- **Alerts**: System-generated warnings

### Individual Insights

#### Email Analysis
- **Validation**: Email format and domain verification
- **Historical Data**: First/last seen dates
- **Risk Assessment**: Email risk score (0-1 scale)
- **Behavioral Metrics**: Mailbox velocity, disposable email detection
- **Domain Analysis**: Domain creation date, name matching

#### Phone Analysis
- **Validation**: Phone number format verification
- **Line Type**: Mobile, landline, VoIP classification
- **Carrier Information**: Telecom provider details
- **Name Matching**: Correlation with provided names

#### Address Analysis
- **Validation Levels**: Street-level accuracy verification
- **Historical Data**: First/last seen tracking
- **Relationship Analysis**: Billing/shipping address correlation
- **Name Matching**: Address-to-name verification

#### IP Address Analysis
- **Geographic Data**: Distance from billing/shipping addresses
- **Connection Type**: Cable, DSL, mobile network classification
- **Historical Tracking**: Last seen information

#### Risk Scoring
- **IP Risk Score**: 0-1 scale risk assessment
- **Identity Risk Score**: Numerical risk rating with reason codes
- **Payment Analysis**: Merchant category spending ratios

#### Payment Card Analysis
- **Cardholder History**: Name usage tracking
- **Velocity Metrics**: Transaction frequency analysis

## Data Validation and Quality

### Validation Levels
- **valid_to_street**: Address verified to street level
- **no-match**: No correlation found between data points
- **no_relationship**: No established connection between addresses

### Alert Types
- System limitation notifications
- Compliance-related restrictions
- Data quality warnings

### Warning Categories
- Invalid data format notifications
- Missing required field alerts
- Syntax error identification

## Use Cases

### Fraud Prevention
- Pre-authorization risk assessment
- Real-time transaction scoring
- Device fingerprint analysis
- Identity verification

### Risk Management
- Customer behavior analysis
- Geographic risk assessment
- Velocity checking
- Historical pattern recognition

### Compliance
- Regulatory requirement adherence
- Data privacy protection
- Cross-border transaction monitoring

## Best Practices

### Data Collection
- Provide complete device information for accurate device insights
- Include both billing and shipping addresses when available
- Submit all available contact information for comprehensive analysis

### Implementation
- Use appropriate regional endpoints based on merchant location
- Implement proper error handling for API responses
- Cache results appropriately to optimize performance
- Monitor API response alerts and warnings

### Security
- Encrypt sensitive data in transit
- Implement proper authentication mechanisms
- Follow PCI DSS compliance requirements
- Protect customer privacy per applicable regulations

## Integration Considerations

### Performance
- API designed for real-time transaction processing
- Response times optimized for e-commerce checkout flows
- Global infrastructure for reduced latency

### Scalability
- Supports high-volume transaction processing
- Regional endpoints for geographic distribution
- Load balancing across multiple data centers

### Monitoring
- Response header includes correlation ID for tracking
- Structured error responses for debugging
- Alert system for unusual patterns or system issues