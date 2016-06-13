# Kit Integration Development

This guide is meant for integration partners who would like add their own SDK or functionality to the mParticle platform. mParticle integrates with dozens of partners in the mobile app ecosystem, and each integration is unique. Whereas most integration are via our Firehose API, or developed internally for the server-side, the mParticle mobile SDKs are designed to be extensible in the form of ["kits"](https://github.com/mParticle/mparticle-apple-sdk#get-the-sdk) for client-side integrations.

### Kit Overview

The mParticle Core iOS and Android SDKs are responsible for detecting, initializing, and forwarding data to the kit framework. By default, the Core SDK dependency does not include any kits - each desired kit must be specified as an additional dependency. The kit framework allows you to hook into and listen for mParticle's public APIs as well as crucial application lifecycle events. It's the responsibility of the kit implementation to then map those APIs onto the respective partner APIs. Kits will often include a 3rd-party SDK, or they might just contain a bit of additional functionality.

### Configuration

At runtime, the Core SDKs will receive configuration from the mParticle server, instructing it of which kits it should initialize. In a typical scenario whereby a kit wraps/embeds a 3rd-party SDK, the configuration will include a map of settings, including the API key/credentials that the given SDK needs in order to be initialized. Customers use the mParticle platform UI to enable kits and input their credentials.

### Getting Started

mParticle provides a sample repository that you can fork and make your own, and then submit for review. To get started, fork, clone, or download the code. If you'd like to iterate in private, you can push your code to a private repository and work with the mParticle partnerships and engineering team to get your code reviewed.

Get the example kit implementation [here](https://github.com/mParticle/mparticle-apple-integration-example)

### Implementation

In your fork you will find a repository with a directory structure as following:

```
mparticle-apple-integration-example
|
|–– mParticle-CompanyName
|   |–– MPKitCompanyName.h
|   |–– MPKitCompanyName.m
|–– LICENSE
|–– mParticle-CompanyName.podspec
|–– README.md
```

Probably the first thing that needs to be done is to replace the placeholder `CompanyName` with your actual company name. In addition to file and directory names, the change is needed inside the following files:

* **MPKitCompanyName.h**
```objective-c
@interface MPKitCompanyName : NSObject <MPKitProtocol>
```
* **MPKitCompanyName.m**
```objective-c
@implementation MPKitCompanyName
```
* **mParticle-CompanyName.podspec** (Everywhere where applicable)
```javascript
Pod::Spec.new do |s|
    s.name             = "mParticle-CompanyName"
    s.summary          = "CompanyName integration for mParticle"

    s.description      = <<-DESC
                       This is the CompanyName integration for mParticle.
                       DESC

    s.source           = { :git => "https://github.com/mparticle-integrations/mparticle-apple-integration-companyname.git", :tag => s.version.to_s }
    s.ios.source_files      = 'mParticle-CompanyName/*.{h,m,mm}'
    s.ios.dependency 'CompanyName', '9.9.9'
end
```

Inside **MPKitCompanyName.m** (now renamed) you will need to enter your kit code in the following method:
```objective-c
+ (NSNumber *)kitCode {
    return @999; // Example only kit code
}
```

Kit codes are unique and are your identification with mParticle services.

[MPKitProtocol.h](https://github.com/mParticle/mparticle-apple-sdk/blob/master/mParticle-Apple-SDK/Kits/MPKitProtocol.h)
