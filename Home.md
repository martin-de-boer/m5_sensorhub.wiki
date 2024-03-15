Welcome to the m5_sensorhub wiki!

# Wiring and installation
Please follow the guide as written in the _readme.md_ file or visit the following page: [readme website](https://martin-de-boer.github.io/m5_sensorhub/)

The image above is a sketch of how the M5stack is connected to a netwerk. For this netwerk we used several components. We used the M5stack with its own components connected with a POE injector via an ethernet cable. This POE injector is via its own ethernet cable connected with the router. This way, a laptop or computer can easily be connected to the router with WiFi. In the next few paragraphs we explain in more detail what each component does.

## M5stack
The M5stack can load an Arduino code to gather information from it's sensors. For this, it uses several libraries which will be explained.

### 