## Overview

The `Assets_Registry` class in the `AdvancedAds\Framework` namespace is designed to handle the registration and management of stylesheets and scripts required for plugin functionality. This abstract class provides a structured way to enqueue, dequeue, register, deregister, and check the status of scripts and styles in WordPress.

## Methods

### Abstract Methods

- **`get_base_url()`**
  - **Description**: Returns the base URL for plugin local assets.
  - **Return Type**: `string`

- **`get_prefix()`**
  - **Description**: Provides a prefix to ensure unique handles for assets.
  - **Return Type**: `string`

- **`get_version()`**
  - **Description**: Retrieves the version for the plugin's local assets.
  - **Return Type**: `string`

### Public Methods

- **`prefix_it($handle)`**
  - **Description**: Adds the prefix to the asset handle to make it unique.
  - **Parameters**:
    - `$handle` (`string`): Name of the asset.
  - **Return Type**: `string`

- **`register_styles()`**
  - **Description**: Register all styles. (To be implemented in subclass)
  - **Return Type**: `void`

- **`register_scripts()`**
  - **Description**: Register all scripts. (To be implemented in subclass)
  - **Return Type**: `void`

## Usage Examples

### Creating an Asset Registry class from extending it

```php
class My_Assets extends AdvancedAds\Framework\Assets_Registry {

    public function get_base_url(): string {
        return plugin_dir_url( __FILE__ ) . 'assets/';
    }

    public function get_prefix(): string {
        return 'my-plugin';
    }

    public function get_version(): string {
        return '1.0.0';
    }

    public function register_scripts(): void {
        $this->register_script('example-script', 'js/example.js', ['jquery'], null, true);
    }

    public function register_styles(): void {
        $this->register_style('example-style', 'css/example.css', [], null, 'all');
    }
}

// Note: this is not needed in our case as we have loader to handle integration.
$assets = new My_Assets();
$assets->hooks();
```

### Method Usage

```php
// Enqueueing an asset
$assets->enqueue_script('example-script'); 
$assets->enqueue_style('example-style');

// Dequeuing an asset
$assets->dequeue_script('example-script');
$assets->dequeue_style('example-style');

// Deregistering an asset
$assets->deregister_script('example-script');
$assets->deregister_style('example-style');

// Checking if an asset is Enqueued
$is_enqueued = $assets->is_script('example-script', 'enqueued');
$is_enqueued = $assets->is_style('example-style', 'enqueued');

// Add inline data
$assets->inline_script('example-script', 'console.log("Inline script added!");');
$assets->inline_style('example-style', 'body { background-color: #f0f0f0; }');
```