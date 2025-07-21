# Structure of `mc_std`
When a datapack is structured, it can have multiple namespaces, which are defined
in the `data/` directory. Here's the raw structure of the datapack:
```txt
mc_std/
├── data/
│   ├── core_std/
│   │   └── ...
│   ├── docs_std/
│   │   └── ...
│   ├── minecraft/
│   │   └── ...
│   └── std/
│       └── ...
├── mcdoc/
│   └── ...
├── .gitignore
├── LICENSE
├── pack.mcmeta
└── README.md
```
Like the file structure suggests, there are 4 namespaces in the `data/` directory:
`core_std/`, `docs_std/`, `minecraft/` and `std/`. The `minecraft/` namespace will
be ignored, since it only contains the bindings that initialise and keep the
datapack running. That leaves the datapack with 3 relevant namespaces, each
serving a different purpose:

# `std` namespace ✔️ 
The `std` namespace contains all the functions the user is meant to use, not only
because it is structured to contain all the relevant functionality of the datapack,
but also because the functions defined in it try to do various checks on the user's
input. 

These functions also display error messages in the chat when the input may
seem correct, but a mistake is made:

<img width="657" height="59" alt="err_msg" src="https://github.com/user-attachments/assets/e4de3442-fc44-438c-a9b7-72269625e265" />

# `docs_std` namespace ✔️ 
The `docs_std` namespace imitates the structure of the `std` namespace, however, the
functions contained within don't expect any input parameters, and the functions of 
this namespace only print the documentation of the `std` functions. This is so that
the user can easily check the documentation of a function in the in-game chat by
just typing the _docs__ prefix in the function name when calling a function.

Example:

In this example, we'll try to call the `std:math/max` function from the chat.

<img width="626" height="116" alt="func_suggestion" src="https://github.com/user-attachments/assets/d9e16411-e0c2-4b36-8778-13322ca00c06" />

When typing the function, Minecraft also suggests the documentation function.

In this example, if we execute the suggested `/function docs_std:math/max` 
command, we get the result in the following image:

<img width="626" height="342" alt="doc" src="https://github.com/user-attachments/assets/1de93ac3-d8ad-4b47-aae0-000aad0d9787" />

# `core_std` namespace ⚠️  
This is the core namespace, i.e. it contains the private/unsafe functions that the 
`std`/public functions use internally. Since these functions are not documented and
make unsafe operations with macros: <ins>the use of these functions is not
encouraged</ins>!