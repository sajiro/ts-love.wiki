### Package fix
![image](https://user-images.githubusercontent.com/2696350/233790850-1c9b95e1-fc07-48d8-9b8c-ff6c4afbc06d.png)

<img width="191" alt="image" src="https://user-images.githubusercontent.com/2696350/222259663-bce3c0e1-2bfd-4d0d-b595-98199eeebd86.png">


{
  "root": true,
  "parser": "@typescript-eslint/parser",
  "plugins": [
    "@typescript-eslint",
    "header",
    "filename-rules"
  ],
  "extends": [
    "eslint:recommended",
    "plugin:@typescript-eslint/eslint-recommended",
    "plugin:@typescript-eslint/recommended",
    "plugin:react-hooks/recommended",
    "plugin:storybook/recommended",
    "./eslint-filename"
  ],
  "ignorePatterns": [
    "node_modules",
    "types"
  ],
  "rules": {
    "eqeqeq": "error",
    "header/header": [
      "error",
      "line",
      [{"pattern":"Copyright \\d{4} aaaaaa"}],
      2
    ],
    "no-console": "error",
    "no-useless-escape": "warn",
    "object-shorthand": ["error", "always"], 
    "react-hooks/exhaustive-deps": "off",
    "require-await": "error",
    "@typescript-eslint/no-explicit-any": "error",
    "@typescript-eslint/no-inferrable-types": "warn",
    "@typescript-eslint/no-non-null-assertion": "error",
    "@typescript-eslint/no-unused-vars": [
      "error",
      {
        "argsIgnorePattern": "^_"
      }
    ]
  },
  "overrides": [
    {
      "files": ["*.test.*", "*.stories.tsx"],
      "rules": {
        "no-console": "off",
        "@typescript-eslint/ban-ts-comment": "off"
      }
    },
    {
      "files": ["*.stories.tsx"],
      "rules": {
        "storybook/csf-component": "error",
        "storybook/hierarchy-separator": "error",
        "storybook/prefer-pascal-case": "error"
      }
    }
  ]
}








