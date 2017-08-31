# How to write a Block (*slightly outdated*)

## Step 1: Create the file

Create a block by copying the template: `cp src/blocks/template.rs src/blocks/<block_name>.rs` Obviously, you have to be in the main repo directory and replace `<block_name>` with the name of your block.

## Step 2: Populate the struct

Your block needs a struct to store it's state. First, replace all the occurrences of 'Template' in the file with the name of your block. Then edit the struct and add all Fields which you may need to store either options from the block config or state values (e.g. free disk space or current load). Use Widgets to display something in the i3Bar, you can have multiple Text or Button widgets on a Block. These have to be returned in the view() function and they need to be updated from the update() function. They also handle icons and theming for you.

## Step 3: Implement the `ConfigBlock` trait

The `ConfigBlock` trait combines a constructor (`new(...)`) and an associated configuration type to form a block that can be instantiated from a piece of TOML (from the block configuration). The associated type has to be a deserializable struct, which you can then use to get your configurations from. The template shows you how to instantiate a simple Text widget. For more info on how to use widgets, just look into other Blocks. More documentation to come. The sender object can be used to send asynchronous update request for any block from a separate thread, provide you know the Block's ID. This advanced feature can be used to reduce the number of system calls by asynchronously waiting for events. A usage example can be found in the Music block, which updates only when dbus signals a new song.

Example:

```rust
impl ConfigBlock for Template {
    type Config = TemplateConfig;

    fn new(block_config: Self::Config, config: Config, tx_update_request: Sender<Task>) -> Result<Self> {
        Ok(Template {
            id: Uuid::new_v4().simple().to_string(),
            update_interval: block_config.interval,
            text: TextWidget::new(config.clone()).with_text("Template"),
            tx_update_request: tx_update_request,
            config: config,
        })
    }
}
```

## Step 4: Implement the `Block` trait

This is required in addition to the `ConfigBlock` trait and is used to interact with a block after it has been instantiated from `ConfigBlock`.

This trait defines the following features:

### `fn update(&mut self) -> Result<Option<Duration>>` (Required if you don't want a static block)

Use this function to update the internal state of your block, for example during periodic updates. Return the duration until your block wants to be updated next. For example, a clock could request only to be updated every 60 seconds by returning Some(Duration::new(60, 0)) every time. If you return None, this function will not be called again automatically.

Example:
```rust
fn update(&mut self) -> Result<Option<Duration>> {
      self.time.set_text(format!("{}", Local::now().format(&self.format)));
      Some(self.update_interval.clone())
}
```

### `fn view(&self) -> Vec<&I3BarWidget>` (Required)

Use this function to return the widgets that comprise the UI of your component. The music block may, for example, be comprised of a text widget and multiple buttons. Use a vec to wrap the references to your view.

Example:
```rust
fn view(&self) -> Vec<&I3BarWidget> {
      vec![&self.time]
}
```

### `fn id(&self) -> &str` (Required)

You need to return a unique identifier for your block here. In the template you will already find a UUID implementation being used here. This is needed, for example, to send update requests (callbacks) from a different thread.

Example:
```rust
fn id(&self) -> &str {
      &self.id
}
```


### `fn click(&mut self, event: &I3BarEvent) -> Result<()>` (Optional)

Here you can react to the user clicking your block. The I3BarEvent instance contains all fields to describe the click action, including mouse button and location down to the pixel. You may also update the internal state here. **Note that this event is sent to every block on every click**. *To filter, use the event.name property, which corresponds to the name property on widgets!*

Example:
```rust
fn click(&mut self, event: &I3BarEvent) -> Result<()> {
    if event.name.is_some() {
        let action = match &event.name.clone().unwrap() as &str {
              "play" => "PlayPause",
              "next" => "Next",
              "prev" => "Previous",
              _ => ""
        };
    }
    Ok(())
}
```

## Step 5: Register your Block

Edit `src/blocks/mod.rs` and add:
1. A module export line:      `pub mod <name>;`
2. A use directive:           `use self::<name>::*;`
3. Add a string-mapping to the `blocks!` macro: `"<name>" => <name>,`

**Congratulations** You're done. Recompile and just add the block to your config file now.

## Optional Step 6: Profile your block
Use this feature to optimize the performance of your block. Use it by compiling debug with `cargo build`, then call ` target/debug/i3status-rs <your config with your block> --profile <name of your block>`. It will output a file with profiling data from your block, analyze it with pprof.