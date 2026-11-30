> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

<div align="center">

**Russian** · [English](README.en.md)

</div>

# 1C Form.bin Parser & Compiler

A toolkit for parsing and assembling binary form files for 1C:Enterprise, as well as converting legacy ordinary forms to managed forms.

The project can:
- parse `Form.bin` into a data structure;
- extract form module code;
- parse the curly-brace representation of the form structure;
- generate `Form.xml` (managed form);
- generate a web JSON schema for assembling the form on a website;
- compare the generated managed form with a reference `Form.xml`;
- generate a human-readable text description;
- assemble `Form.bin` back from code and structure;
- restore `Form.bin` 1:1 from an already parsed file.

## Directory structure

```text
v8form-parser-v2/
├── parsers/                   # канонический пакет с реализацией
│   ├── form_bin_compiler.py   # сборка Form.bin
│   ├── form_bin_parser_v2.py  # бинарный парсер Form.bin
│   ├── form_structure_parser.py  # парсер curly-brace -> ParsedForm AST
│   ├── form_type_mapper.py    # UUID/типы контролов
│   ├── form_xml_generator.py  # генератор управляемой Form.xml
│   ├── form_web_schema.py     # генератор web JSON schema
│   ├── form_xml_reader.py     # лёгкий ридер управляемой Form.xml
│   ├── form_comparison.py     # отчёт сравнения структур
│   ├── form_converter.py      # CLI: легаси -> управляемая + JSON + сравнение
│   ├── form_text_generator.py # текстовое описание
│   └── ...                    # прочие парсеры метаданных
├── test-forms/                # тестовые формы 1С (не в git)
└── tests/                     # исходники тестов
```

## Installation

There are no dependencies; only the Python 3.6+ standard library is used.

If you use the files directly from this folder, run the examples from the `v8form-parser-v2` directory.
If you want to import them from another project, add this directory to `PYTHONPATH`.

## Quick reference

- Standard assembly: `module_code` + `form_structure_text`.
- Exact 1:1 assembly: `source_form_data` from `V8FormBinParser.parse(...)`.
- JSON export: `--json-mode semantic|lossless`.
- `lossless` is stored under `semantic.lossless` and keeps raw bytes in base64.

## Quick commands

```bash
# Конвертация легаси Form.bin в управляемую форму + web JSON + сравнение
python -m parsers.form_converter input.bin out_dir --reference reference/Form.xml

# Только управляемая Form.xml
python -m parsers.form_xml_generator input.bin output/Form.xml

# JSON-экспорт / сборка Form.bin
python -m parsers.form_bin_compiler --json-mode semantic input.bin output.json
python -m parsers.form_bin_compiler --json-mode lossless input.bin output.json
python -m parsers.form_bin_compiler --exact input.bin output/Form.bin
```

Reference files:
- `HISTORY.md` - change history.
- `TODO.md` - short list of next steps.

## API Reference

### `V8FormBinParser` — binary parser

File: `parsers/form_bin_parser_v2.py`

```python
from parsers.form_bin_parser_v2 import V8FormBinParser

parser = V8FormBinParser()
result = parser.parse(Path("Form.bin"))
```

Returns `FormData`:

| Field | Type | Description |
|------|-----|----------|
| `file_path` | `str` | path to the file |
| `header` | `FormBinHeader` | file header |
| `index_values` | `List[int]` | index table values |
| `sections` | `List[SectionDescriptor]` | section descriptors |
| `form_structure_text` | `str` | curly-brace structure text |
| `module_code` | `str` | form module code |
| `module_code_section_index` | `int` | индекс секции кода модуля |

### `FormStructureParser` — парсер curly-brace

Файл: `parsers/form_structure_parser.py`

```python
from parsers.form_structure_parser import FormStructureParser, ParsedForm

parser = FormStructureParser()

parsed: ParsedForm = parser.parse(form_structure_text)
parsed: ParsedForm = parser.parse_enriched(form_structure_text)
```

Возвращает `ParsedForm`:

| Поле | Тип | Описание |
|------|-----|----------|
| `form_type` | `int` | тип формы |
| `form_type_name` | `str` | строковое имя типа |
| `title` | `str` | заголовок формы |
| `width` | `int` | ширина |
| `height` | `int` | высота |
| `controls` | `List[FormControl]` | элементы управления |
| `hierarchy` | `List[Tuple[int, int]]` | иерархия (ребёнок, родитель) |
| `attributes` | `List[FormAttribute]` | атрибуты формы |
| `data_bindings` | `List[FormDataBinding]` | привязки данных |
| `commands` | `List[FormCommand]` | команды формы |
| `events` | `List[FormEvent]` | события формы |
| `properties` | `Dict[str, Any]` | прочие свойства |

### `FormXmlGenerator` — генератор XML

Файл: `parsers/form_xml_generator.py`

```python
from parsers.form_xml_generator import FormXmlGenerator

gen = FormXmlGenerator()
xml = gen.generate(parsed_form)
```

Генерирует `Form.xml` в формате управляемой формы.

### `FormWebSchemaGenerator` — web JSON schema

Файл: `parsers/form_web_schema.py`

```python
from parsers.form_web_schema import FormWebSchemaGenerator

gen = FormWebSchemaGenerator()
schema = gen.generate(parsed_form)
```

Генерирует чистую JSON-схему (структура, типы, привязки, события, иерархия,
списки выбора), по которой вебсайт может собрать форму.

### `FormXmlReader` + `compare_forms` — сравнение

Файлы: `parsers/form_xml_reader.py`, `parsers/form_comparison.py`

```python
from parsers.form_xml_reader import FormXmlReader
from parsers.form_comparison import compare_forms, render_report

ref = FormXmlReader().read(Path("reference/Form.xml"))
report = compare_forms(parsed_form, ref, "Форма")
print(render_report(report))
```

Сравнивает структуру (контролы, атрибуты, команды, события, иерархию).
Код модуля — только в разрезе привязанных обработчиков событий.

### `FormTextGenerator` — текстовое описание

Файл: `parsers/form_text_generator.py`

```python
from parsers.form_text_generator import FormTextGenerator

gen = FormTextGenerator()
text = gen.generate(parsed_form, module_code=result.module_code)
```

Генерирует текстовое описание формы.

### `FormBinCompiler` — компилятор `Form.bin`

Файл: `parsers/form_bin_compiler.py`

```python
from parsers.form_bin_compiler import FormBinCompiler

compiler = FormBinCompiler()
data = compiler.compile(
    module_code="Процедура ПриОткрытии()\nКонецПроцедуры",
    form_structure_text="{27,\n{18,...}\n}",
)
```

Чтобы получить бинарник 1:1, передайте `source_form_data` из `V8FormBinParser.parse(...)`.

## Командная строка

### Конвертация легаси формы в управляемую

```bash
python -m parsers.form_converter input.bin out_dir --reference reference/Form.xml
```

Создаёт в `out_dir`:
- `Form.xml` — управляемая форма;
- `form.schema.json` — web JSON schema;
- `comparison.txt` — отчёт сравнения с эталоном (если задан `--reference`).

### Чтение `Form.bin`

```bash
python -m parsers.form_bin_parser_v2 test-forms/DataProcessors/2/Form.bin --json
```

### Сборка `Form.bin`

```bash
python -m parsers.form_bin_compiler input.json output/Form.bin
python -m parsers.form_bin_compiler lossless.json output/Form.bin
python -m parsers.form_bin_compiler --exact test-forms/DataProcessors/2/Form.bin output/Form.bin
```

### JSON-экспорт

```bash
python -m parsers.form_bin_compiler --json-mode semantic input.bin output.json
python -m parsers.form_bin_compiler --json-mode lossless input.bin output.json
```

Формат JSON:

```json
{
  "kind": "semantic",
  "file": "test-forms/DataProcessors/2/Form.bin",
  "header": {
    "magic_b64": "////fw==",
    "format_version": 512,
    "section_count": 2,
    "reserved": 0
  },
  "sections": [],
  "module_code": "...",
  "form_structure_text": "...",
  "lossless": {
    "header": {
      "magic_b64": "////fw==",
      "format_version": 512,
      "section_count": 2,
      "reserved": 0
    },
    "sections": [],
    "module_code_b64": "...",
    "form_structure_text_b64": "..."
  }
}
```

## Тесты

Тесты лежат в каталоге `tests/`.

Файлы:
- `tests/test_form_bin_compiler.py`
- `tests/test_form_structure_parser.py`
- `tests/test_form_xml_generator.py`
- `tests/test_review_forms.py` — конвейер легаси → управляемая форма на реальных формах

Тестовые формы для прогона лежат в `test-forms/` (не в git — добавьте свои).

## Поддерживаемые элементы

Сопоставление UUID и типов элементов управления находится в `parsers/form_type_mapper.py`.

Основные типы:
- `UsualGroup`
- `InputField`
- `LabelField`
- `Button`
- `CheckBoxField`
- `RadioButtonField`
- `CalendarField`
- `ProgressBarField`
- `TrackBarField`
- `Splitter`
- `Table`
- `SpreadSheetDocumentField`
- `PictureField`
- `GraphicalSchemaField`
- `ChartField`
- `PivotChartField`
- `GeographicalSchemaField`
- `HTMLDocumentField`
- `ColumnGroup`
- `AutoCommandBar`

Дополнительно извлекаются: tooltip/комментарий контрола, колонки таблиц,
data bindings (DataPath), обработчики событий элементов.

## Примечания

- Проект ориентирован на обычные формы 1С и их бинарное представление `Form.bin`.
- Для обогащённого разбора структуры используйте `FormStructureParser.parse_enriched()`.
- Генерация XML, web JSON и текста строится поверх `ParsedForm`.
- Компилятор и парсер ориентированы на round-trip: `Form.bin` → структура → `Form.bin`.


---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
