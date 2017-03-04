Zest use a lot of hooks to allow plugins modify Zest system.

# How it works?

In your plugin, you have to register your own hooks, filter or action :

    use Zest\Core\HookManager as Hook;
    Hook::register_filter('editor_add_content', ["\Plugins\FilesManager\Hooks\Editor", "add_button"]);
    Hook::register_action('add_item_root_menu', ["\Plugins\FilesManager\Hooks\Menus", "add_links"]);

## Class using

You can use hooks in class. For this, you have to specify an array with classname and method to call :

    Zest\Core\HookManager::register_filter('hook_to_call', ["NamespaceWithClassname", "method"]);

## Function using

Or you can use a simple function. But you'll have to include yourself the file if it's in different file :

    require 'my_hooks_functions';
    Zest\Core\HookManager::register_action('hook_to_call', "function");