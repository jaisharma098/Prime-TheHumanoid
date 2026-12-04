# Model design guide

Source: `.cursor/rules/model-design-guide.mdc` (always apply)

- the files that need to be generated are step file, a print stl file that only contains that parts that needs to be printed, a 3mf file and other design files look at the bodyparts/shouder folder. along with the design files, a bom file in which list only the purchasable and sourced parts.

- remember that we have a bambu labs p2s 3d printed with petg and pla available.

- when creating or changing a 3D part, follow [humanoid-cad-skill.md](humanoid-cad-skill.md) before writing geometry.

- after succesfully creating any design always check if all the parts are properly stable and have enough necessary support required for proper functioning. also verify if the assembling is possible. check all the parts separately in step by step assembling.
