# Generals Zero Hour Modding – Claude Skill

A [Claude](https://claude.ai) skill that helps you create and debug mods for
**Command & Conquer: Generals – Zero Hour**: INI editing (units, weapons, armor, upgrades, command buttons),
BIG archive packaging, CSF text strings and W3D 3D models through Blender.

Made by **Ibrahim Maqtoush** ([@Zasnit1](https://github.com/Zasnit1)).

## What's inside

```
generals-zero-hour-modding/
├── SKILL.md                         # instructions Claude reads
├── references/
│   ├── ini-reference.md             # INI syntax and example blocks
│   ├── w3d-blender-workflow.md      # Blender W3D import/export workflow
│   └── troubleshooting.md           # crashes, missing text, invisible units
└── tools/
    ├── io_mesh_w3d_v0.7.2.zip       # OpenSAGE Blender W3D add-on (LGPL-3.0)
    └── README.md                    # credits and license of the add-on
```

## Install the skill

**Claude app (claude.ai / desktop):**
1. Click *Code > Download ZIP* on this page.
2. In Claude, open *Settings > Capabilities > Skills* and upload the ZIP (the folder that contains `SKILL.md`).

**Claude Code:**
```bash
git clone https://github.com/Zasnit1/generals-zero-hour-modding.git ~/.claude/skills/generals-zero-hour-modding
```

Then just ask Claude things like:
- "Add a new heavy tank to the USA war factory"
- "Make the Overlord's gun 20% stronger"
- "My game crashes after I edited Weapon.ini – here is ReleaseCrashInfo.txt"
- "How do I import a Zero Hour model into Blender and export it back?"

## Credits

The bundled Blender add-on (`tools/io_mesh_w3d_v0.7.2.zip`) is **not** my work. It is the
[OpenSAGE Blender Plugin](https://github.com/OpenSAGE/OpenSAGE.BlenderPlugin) by the OpenSAGE developers
(Stephan Vedder, Michael Schnabel and contributors), licensed under **LGPL-3.0**. See [`tools/README.md`](tools/README.md).

## License

The skill text (`SKILL.md`, `references/`, this README) is released under the MIT License – see [`LICENSE`](LICENSE).
The bundled add-on keeps its own license (LGPL-3.0).

Command & Conquer and Generals are trademarks of Electronic Arts. This is a fan project, not affiliated with EA.

---

# مهارة صناعة مودات Generals Zero Hour لـ Claude

مهارة (Skill) لـ Claude تساعدك في صناعة وإصلاح مودات لعبة **Command & Conquer: Generals – Zero Hour**:
تعديل ملفات INI (الوحدات، الأسلحة، الدروع، الترقيات، أزرار البناء)، وتجميع ملفات BIG، ونصوص CSF،
والمجسمات ثلاثية الأبعاد W3D عن طريق Blender.

من إعداد **إبراهيم مقطوش**.

## طريقة التثبيت

**تطبيق Claude:** نزّل المستودع كملف ZIP من زر *Code > Download ZIP*، ثم من *Settings > Capabilities > Skills* ارفع الملف.

**Claude Code:** انسخ المستودع إلى المجلد `~/.claude/skills/generals-zero-hour-modding` (الأمر موجود في الأعلى).

بعدها اطلب من Claude مثلاً: "أضف دبابة جديدة لمصنع أمريكا" أو "اللعبة تكرش بعد ما عدلت Weapon.ini".

## الحقوق

إضافة Blender الموجودة في مجلد `tools` ليست من عملي، وهي من مشروع
[OpenSAGE Blender Plugin](https://github.com/OpenSAGE/OpenSAGE.BlenderPlugin) ومرخّصة برخصة LGPL-3.0.
محتوى المهارة نفسه مرخّص برخصة MIT.
