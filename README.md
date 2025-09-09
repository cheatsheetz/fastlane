# Fastlane Cheat Sheet

## Quick Reference

Fastlane is an open-source platform that automates building, testing, and releasing mobile apps for iOS and Android.

### Setup and Installation

```bash
# Install fastlane
gem install fastlane

# Or with Bundler
echo "gem 'fastlane'" >> Gemfile
bundle install

# Initialize fastlane in project
cd your_project_folder
fastlane init

# Available init options:
# 1. Automate screenshots
# 2. Automate beta distribution  
# 3. Automate App Store distribution
# 4. Manual setup
```

## Core Concepts

### Fastfile Structure

```ruby
# fastlane/Fastfile
default_platform(:ios)

platform :ios do
  desc "Generate screenshots"
  lane :screenshots do
    capture_screenshots
  end

  desc "Submit a new Beta Build to Apple TestFlight"
  lane :beta do
    increment_build_number(xcodeproj: "MyApp.xcodeproj")
    build_app(workspace: "MyApp.xcworkspace", scheme: "MyApp")
    upload_to_testflight
  end

  desc "Deploy a new version to the App Store"
  lane :release do
    increment_version_number
    build_app(workspace: "MyApp.xcworkspace", scheme: "MyApp")
    upload_to_app_store
  end
end

platform :android do
  desc "Submit a new Beta Build to Google Play Console"
  lane :beta do
    gradle(task: "clean assembleRelease")
    upload_to_play_store(track: 'beta')
  end

  desc "Deploy a new version to Google Play"
  lane :release do
    gradle(task: "clean bundleRelease")
    upload_to_play_store
  end
end
```

### Appfile Configuration

```ruby
# fastlane/Appfile

# iOS
app_identifier("com.yourcompany.yourapp")
apple_id("your-email@example.com")
team_id("TEAM_ID")

# Android  
json_key_file("/path/to/your/play-store-service-account.json")
package_name("com.yourcompany.yourapp")
```

## iOS Automation

### Building and Code Signing

```ruby
# Build iOS app
lane :build do
  # Automatic code signing
  build_app(
    workspace: "MyApp.xcworkspace",
    scheme: "MyApp",
    export_method: "app-store"
  )
end

# Manual code signing
lane :build_manual do
  # Get certificates and provisioning profiles
  match(type: "appstore")
  
  build_app(
    workspace: "MyApp.xcworkspace",
    scheme: "MyApp",
    export_method: "app-store",
    codesigning_identity: "iPhone Distribution: Your Company",
    export_options: {
      provisioningProfiles: {
        "com.yourcompany.yourapp" => "MyApp App Store"
      }
    }
  )
end

# Certificate management with match
lane :certificates do
  match(
    type: "development",
    app_identifier: ["com.yourcompany.yourapp"]
  )
  
  match(
    type: "appstore", 
    app_identifier: ["com.yourcompany.yourapp"]
  )
end
```

### Testing

```ruby
# Run tests
lane :test do
  run_tests(
    workspace: "MyApp.xcworkspace",
    scheme: "MyApp",
    device: "iPhone 13",
    clean: true
  )
end

# Code coverage
lane :coverage do
  run_tests(
    workspace: "MyApp.xcworkspace",
    scheme: "MyApp",
    code_coverage: true
  )
  
  # Generate coverage report
  slather(
    cobertura_xml: true,
    jenkins: true,
    scheme: "MyApp",
    workspace: "MyApp.xcworkspace"
  )
end

# UI Tests and screenshots
lane :screenshots do
  capture_screenshots(
    workspace: "MyApp.xcworkspace",
    scheme: "MyAppUITests"
  )
  
  frame_screenshots(
    white: true,
    path: "./fastlane/screenshots"
  )
end
```

### App Store Deployment

```ruby
# TestFlight deployment
lane :beta do
  # Increment build number
  increment_build_number(
    build_number: latest_testflight_build_number + 1
  )
  
  # Build the app
  build_app(
    workspace: "MyApp.xcworkspace",
    scheme: "MyApp"
  )
  
  # Upload to TestFlight
  upload_to_testflight(
    beta_app_description: "What's new in this build",
    beta_app_feedback_email: "feedback@yourcompany.com",
    notify_external_testers: true,
    changelog: "Bug fixes and improvements"
  )
  
  # Send Slack notification
  slack(
    message: "New beta build uploaded to TestFlight! 🚀",
    channel: "#releases"
  )
end

# App Store release
lane :release do
  # Increment version
  increment_version_number(
    bump_type: "minor" # or "major", "patch"
  )
  
  # Build for release
  build_app(
    workspace: "MyApp.xcworkspace",
    scheme: "MyApp",
    include_bitcode: true
  )
  
  # Upload metadata and screenshots
  deliver(
    submit_for_review: false,
    automatic_release: false,
    force: true,
    metadata_path: "./fastlane/metadata",
    screenshots_path: "./fastlane/screenshots"
  )
  
  # Or upload binary only
  upload_to_app_store(
    force: true,
    submit_for_review: true,
    automatic_release: false
  )
end
```

## Android Automation

### Building

```ruby
# Build Android APK
lane :build_apk do
  gradle(
    task: "clean assembleRelease",
    print_command: true,
    properties: {
      "android.injected.signing.store.file" => "keystore.jks",
      "android.injected.signing.store.password" => "password",
      "android.injected.signing.key.alias" => "alias",
      "android.injected.signing.key.password" => "password"
    }
  )
end

# Build Android App Bundle
lane :build_bundle do
  gradle(
    task: "clean bundleRelease"
  )
end

# Build with different flavors
lane :build_flavor do |options|
  flavor = options[:flavor] || "production"
  
  gradle(
    task: "clean assemble#{flavor.capitalize}Release"
  )
end
```

### Testing

```ruby
# Unit tests
lane :test do
  gradle(task: "test")
end

# Connected tests (requires device/emulator)
lane :connected_test do
  gradle(task: "connectedAndroidTest")
end

# Lint checks
lane :lint do
  gradle(task: "lint")
end

# Generate test report
lane :test_report do
  gradle(task: "test")
  
  # Upload to test reporting service
  upload_to_testlab(
    gcloud_service_key_file: "service-account.json",
    gcloud_project_id: "your-project-id"
  )
end
```

### Google Play Deployment

```ruby
# Beta release to Internal Testing
lane :internal do
  gradle(task: "clean bundleRelease")
  
  upload_to_play_store(
    track: 'internal',
    aab: 'app/build/outputs/bundle/release/app-release.aab',
    json_key: 'service-account.json'
  )
end

# Beta release to Closed Testing
lane :beta do
  gradle(task: "clean bundleRelease")
  
  upload_to_play_store(
    track: 'beta',
    aab: 'app/build/outputs/bundle/release/app-release.aab'
  )
end

# Production release
lane :release do
  # Increment version code
  increment_version_code(
    gradle_file_path: "app/build.gradle"
  )
  
  gradle(task: "clean bundleRelease")
  
  upload_to_play_store(
    track: 'production',
    aab: 'app/build/outputs/bundle/release/app-release.aab',
    release_status: 'draft' # or 'completed' for immediate release
  )
end

# Staged rollout
lane :rollout do |options|
  rollout_percentage = options[:percentage] || 0.1
  
  upload_to_play_store(
    track: 'production',
    rollout: rollout_percentage.to_s
  )
end
```

## Advanced Features

### Environment Variables and Secrets

```ruby
# Using environment variables
lane :deploy do
  api_key = ENV["APP_STORE_CONNECT_API_KEY"]
  
  app_store_connect_api_key(
    key_id: api_key["key_id"],
    issuer_id: api_key["issuer_id"],
    key_filepath: api_key["key_filepath"]
  )
  
  upload_to_testflight
end

# Using .env files
# Create .env.default, .env.production, etc.
lane :beta do
  # Load environment specific variables
  Dotenv.load('.env.beta')
  
  build_app(scheme: ENV['SCHEME'])
  upload_to_testflight
end
```

### Custom Actions

```ruby
# Define custom action
def send_teams_message(message:, webhook_url:)
  require 'net/http'
  require 'json'
  
  uri = URI(webhook_url)
  http = Net::HTTP.new(uri.host, uri.port)
  http.use_ssl = true
  
  request = Net::HTTP::Post.new(uri)
  request['Content-Type'] = 'application/json'
  request.body = { text: message }.to_json
  
  response = http.request(request)
  UI.success("Teams notification sent") if response.code == '200'
end

# Use custom action
lane :deploy do
  build_app
  upload_to_testflight
  
  send_teams_message(
    message: "New build available on TestFlight! 🎉",
    webhook_url: ENV['TEAMS_WEBHOOK_URL']
  )
end
```

### Error Handling

```ruby
lane :deploy do
  begin
    build_app
    upload_to_testflight
    
    # Success notification
    slack(
      message: "✅ Deploy successful!",
      success: true
    )
    
  rescue => ex
    # Error notification  
    slack(
      message: "❌ Deploy failed: #{ex.message}",
      success: false
    )
    
    # Re-raise the exception
    raise ex
  end
end

# Error handling with ensure
lane :test_and_build do
  begin
    run_tests
    build_app
  rescue => ex
    UI.error("Build failed: #{ex.message}")
  ensure
    # Cleanup actions that always run
    clean_build_artifacts
  end
end
```

## Integrations

### CI/CD Integration

```yaml
# GitHub Actions
name: iOS Build and Deploy

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: macos-latest
    
    steps:
    - uses: actions/checkout@v2
    
    - name: Setup Ruby
      uses: ruby/setup-ruby@v1
      with:
        ruby-version: 2.7
        bundler-cache: true
        
    - name: Setup Xcode
      uses: maxim-lobanov/setup-xcode@v1
      with:
        xcode-version: latest-stable
        
    - name: Install dependencies
      run: bundle install
      
    - name: Run Fastlane
      run: bundle exec fastlane beta
      env:
        MATCH_PASSWORD: ${{ secrets.MATCH_PASSWORD }}
        APP_STORE_CONNECT_API_KEY_ID: ${{ secrets.ASC_KEY_ID }}
```

```groovy
// Jenkins Pipeline
pipeline {
    agent { label 'macos' }
    
    environment {
        FASTLANE_SKIP_UPDATE_CHECK = '1'
    }
    
    stages {
        stage('Setup') {
            steps {
                sh 'bundle install'
            }
        }
        
        stage('Test') {
            steps {
                sh 'bundle exec fastlane test'
            }
        }
        
        stage('Build') {
            steps {
                sh 'bundle exec fastlane beta'
            }
        }
    }
    
    post {
        always {
            archiveArtifacts artifacts: '**/*.ipa', fingerprint: true
        }
    }
}
```

### Notifications

```ruby
# Slack integration
lane :deploy do
  build_app
  upload_to_testflight
  
  slack(
    message: "App successfully uploaded to TestFlight!",
    channel: "#mobile-releases",
    username: "Fastlane Bot",
    icon_url: "https://fastlane.tools/assets/img/fastlane_icon.png",
    payload: {
      "Build Date" => Time.new.to_s,
      "Built by" => "Jenkins"
    }
  )
end

# Discord notification
lane :notify_discord do
  discord_notifier(
    webhook_url: ENV['DISCORD_WEBHOOK_URL'],
    title: "🚀 New Build Available",
    description: "Version #{get_version_number} is ready for testing!",
    color: "good"
  )
end

# Email notification
lane :send_email do
  mailgun(
    to: "team@yourcompany.com",
    subject: "New App Build Ready",
    text: "The latest build has been uploaded to TestFlight.",
    from: "fastlane@yourcompany.com",
    domain: ENV['MAILGUN_DOMAIN'],
    apikey: ENV['MAILGUN_API_KEY']
  )
end
```

## Testing and Quality Assurance

### Screenshot Automation

```ruby
# Configure screenshot generation
lane :screenshots do
  # Clear previous screenshots
  clear_derived_data
  
  # Generate screenshots
  capture_screenshots(
    workspace: "MyApp.xcworkspace",
    scheme: "MyAppUITests",
    devices: [
      "iPhone 12 Pro Max",
      "iPhone 12 Pro", 
      "iPhone 12",
      "iPad Pro (12.9-inch) (5th generation)"
    ],
    languages: ["en-US", "es-ES", "fr-FR"],
    launch_arguments: ["-FASTLANE_SNAPSHOT YES"],
    reinstall_app: true,
    erase_simulator: true
  )
  
  # Frame screenshots
  frame_screenshots(
    white: true,
    path: "./fastlane/screenshots"
  )
  
  # Upload to App Store Connect
  deliver(
    screenshots_path: "./fastlane/screenshots",
    skip_binary_upload: true,
    skip_metadata: true
  )
end
```

### Code Quality

```ruby
# SwiftLint integration
lane :lint do
  swiftlint(
    mode: :lint,
    config_file: ".swiftlint.yml",
    strict: true
  )
end

# Danger integration for PR checks
lane :danger_check do
  danger(
    github_api_token: ENV['GITHUB_API_TOKEN'],
    verbose: true
  )
end

# SonarQube analysis
lane :sonar do
  sonar(
    project_key: "com.yourcompany.yourapp",
    project_name: "Your App",
    project_version: get_version_number,
    sources_path: "./src"
  )
end
```

## Common Patterns

### Multi-environment Deployment

```ruby
# Environment-specific configurations
lane :deploy do |options|
  environment = options[:env] || "staging"
  
  case environment
  when "staging"
    scheme = "MyApp-Staging"
    bundle_id = "com.yourcompany.myapp.staging"
  when "production"
    scheme = "MyApp"
    bundle_id = "com.yourcompany.myapp"
  end
  
  build_app(
    scheme: scheme,
    export_method: "app-store"
  )
  
  upload_to_testflight(app_identifier: bundle_id)
end

# Usage: fastlane deploy env:staging
```

### Version Management

```ruby
# Smart versioning
lane :version_bump do |options|
  ensure_git_status_clean
  
  case options[:type]
  when "major"
    increment_version_number(bump_type: "major")
  when "minor" 
    increment_version_number(bump_type: "minor")
  when "patch"
    increment_version_number(bump_type: "patch")
  else
    increment_build_number
  end
  
  commit_version_bump(
    message: "Version bump to #{get_version_number}(#{get_build_number})"
  )
  
  add_git_tag(
    tag: "v#{get_version_number}-#{get_build_number}"
  )
  
  push_to_git_remote
end
```

## Troubleshooting

### Common Issues

```ruby
# Fix signing issues
lane :fix_signing do
  # Clear derived data
  clear_derived_data
  
  # Reset certificates
  match_nuke(type: "development")
  match_nuke(type: "appstore")
  
  # Regenerate certificates
  match(type: "development", force: true)
  match(type: "appstore", force: true)
end

# Debug build issues
lane :debug_build do
  build_app(
    workspace: "MyApp.xcworkspace",
    scheme: "MyApp",
    clean: true,
    output_directory: "./build",
    output_name: "MyApp-Debug.ipa",
    export_method: "development",
    export_options: {
      compileBitcode: false,
      uploadBitcode: false,
      uploadSymbols: false
    }
  )
end
```

### Logging and Debugging

```ruby
# Enhanced logging
lane :deploy_with_logs do
  UI.message "Starting deployment process..."
  
  begin
    build_app
    UI.success "Build completed successfully"
    
    upload_to_testflight
    UI.success "Upload completed successfully"
    
  rescue => ex
    UI.error "Deployment failed with error: #{ex.message}"
    UI.error ex.backtrace.join("\n")
    raise ex
  end
end
```

## Official Resources

- [Fastlane Documentation](https://docs.fastlane.tools/)
- [Fastlane GitHub](https://github.com/fastlane/fastlane)
- [Available Actions](https://docs.fastlane.tools/actions/)
- [Fastlane Plugins](https://github.com/fastlane/fastlane-plugin-template)
- [Best Practices](https://docs.fastlane.tools/best-practices/continuous-integration/)

## Community

- [Fastlane Community](https://github.com/fastlane/fastlane/discussions)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/fastlane)
- [Twitter @FastlaneTools](https://twitter.com/FastlaneTools)