## Draw rectangle tool

https://user-images.githubusercontent.com/11227020/217039831-d7a14a6d-d954-4fe7-a23c-877d2e9b8343.mp4

```
{
        id = "draw-rectangle-tool",
        formatVersion = "0.1",
        stateMachine = {
            data = {
                parameters = {
                    b = {
                        type = "point-projected-to-ray",
                        point = { type = "point", id = "c" },
                        ray = [{ type = "point", id = "a" }, { type = "vector", id = "xAxis" }],
                    },
                    c = { type = "cursor" },
                    d = {
                        type = "point-projected-to-ray",
                        point = { type = "point", id = "c" },
                        ray = [{ type = "point", id = "a" }, { type = "vector", id = "yAxis" }],
                    },
                    xAxis = { type = "vector-value", value = [1, 0, 0] },
                    yAxis = { type = "vector-value", value = [0, 1, 0] },
                }
            },
            states = [
                {
                    id = "0",
                    visuals = [{ type = "dot", geometry = { type = "cursor" } },],
                },
                {
                    id = "1",
                    visuals = [
                        { type = "dot", geometry = { type = "point", id = "a" } },
                        { type = "dot", geometry = { type = "point", id = "b" } },
                        { type = "dot", geometry = { type = "point", id = "c" } },
                        { type = "dot", geometry = { type = "point", id = "d" } },
                        { type = "line", geometry = [{ type = "point", id = "a" }, { type = "point", id = "b" }] },
                        { type = "line", geometry = [{ type = "point", id = "b" }, { type = "point", id = "c" }] },
                        { type = "line", geometry = [{ type = "point", id = "c" }, { type = "point", id = "d" }] },
                        { type = "line", geometry = [{ type = "point", id = "d" }, { type = "point", id = "a" }] },
                        { type = "triangle-fan", geometry = [{ type = "point", id = "a" }, { type = "point", id = "b" }, { type = "point", id = "c" }, { type = "point", id = "d" }], options = { color = "#778187", opacity = 0.8 } },
                    ],
                },
                {
                    id = "2",
                    visuals = [
                        { type = "dot", geometry = { type = "point", id = "a" } },
                        { type = "dot", geometry = { type = "point", id = "b" } },
                        { type = "dot", geometry = { type = "point", id = "c" } },
                        { type = "dot", geometry = { type = "point", id = "d" } },
                        { type = "line", geometry = [{ type = "point", id = "a" }, { type = "point", id = "b" }] },
                        { type = "line", geometry = [{ type = "point", id = "b" }, { type = "point", id = "c" }] },
                        { type = "line", geometry = [{ type = "point", id = "c" }, { type = "point", id = "d" }] },
                        { type = "line", geometry = [{ type = "point", id = "d" }, { type = "point", id = "a" }] },
                        { type = "triangle-fan", geometry = [{ type = "point", id = "a" }, { type = "point", id = "b" }, { type = "point", id = "c" }, { type = "point", id = "d" }], options = { color = "#778187" } },
                    ],
                },
            ],
            transitions = [
                {
                    from = "0",
                    to = "1",
                    condition = {
                        type = "enter-point",
                        point = { type = "cursor" },
                        saveAsId = "a",
                    },
                },
                {
                    from = "1",
                    to = "2",
                    condition = {
                        type = "enter-point",
                        point = { type = "cursor" },
                        saveAsId = "c",
                    },
                },
            ],
            initState = "0",
            finalStates = ["2"],
        }
    }
```