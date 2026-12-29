Last updated: 2026-12-02

# مكتبة click للغة APL

بناء واجهات سطر الأوامر. كلمات عربية للغة APL تلف حزمة Python الحقيقية `click`.

## التثبيت

```
عمار مكتبة تحميل click
```

أو من داخل مشروعك:

```apl
استورد click
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `click`، فلازم تكون متسطبة:

```
pip install click
```

## الكلمات اللي بتضيفها

**268 عنصراً عربياً** (الدوال: 262، الثوابت: 6).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `كليك_أنواع_UUID_باراميتير_نوع` | `click.types.UUIDParameterType` | دالة |
| `كليك_أنواع_UUID_باراميتير_نوع_كونفيرت` | `click.types.UUIDParameterType.convert` | دالة |
| `كليك_أنواع_بارام_نوع` | `click.types.ParamType` | دالة |
| `كليك_أنواع_بارام_نوع_إلى_معلومات_قاموس` | `click.types.ParamType.to_info_dict` | دالة |
| `كليك_أنواع_بارام_نوع_جلب_ميتافار` | `click.types.ParamType.get_metavar` | دالة |
| `كليك_أنواع_بارام_نوع_جلب_ميسينج_ميساج` | `click.types.ParamType.get_missing_message` | دالة |
| `كليك_أنواع_بارام_نوع_شيل_كومبليت` | `click.types.ParamType.shell_complete` | دالة |
| `كليك_أنواع_بارام_نوع_فيل` | `click.types.ParamType.fail` | دالة |
| `كليك_أنواع_بارام_نوع_قسّم_ينفار_قيمة` | `click.types.ParamType.split_envvar_value` | دالة |
| `كليك_أنواع_بارام_نوع_كونفيرت` | `click.types.ParamType.convert` | دالة |
| `كليك_أنواع_بارام_نوع_معلومات_قاموس` | `click.types.ParamTypeInfoDict` | دالة |
| `كليك_أنواع_تاريخ_وقت_معلومات_قاموس` | `click.types.DateTimeInfoDict` | دالة |
| `كليك_أنواع_تاريخ_ووقت` | `click.types.DateTime` | دالة |
| `كليك_أنواع_تاريخ_ووقت_إلى_معلومات_قاموس` | `click.types.DateTime.to_info_dict` | دالة |
| `كليك_أنواع_تاريخ_ووقت_جلب_ميتافار` | `click.types.DateTime.get_metavar` | دالة |
| `كليك_أنواع_تاريخ_ووقت_كونفيرت` | `click.types.DateTime.convert` | دالة |
| `كليك_أنواع_تشويك` | `click.types.Choice` | دالة |
| `كليك_أنواع_تشويك_إلى_معلومات_قاموس` | `click.types.Choice.to_info_dict` | دالة |
| `كليك_أنواع_تشويك_جلب_ميتافار` | `click.types.Choice.get_metavar` | دالة |
| `كليك_أنواع_تشويك_جلب_ميسينج_ميساج` | `click.types.Choice.get_missing_message` | دالة |
| `كليك_أنواع_تشويك_جلب_ينفاليد_تشويك_ميساج` | `click.types.Choice.get_invalid_choice_message` | دالة |
| `كليك_أنواع_تشويك_شيل_كومبليت` | `click.types.Choice.shell_complete` | دالة |
| `كليك_أنواع_تشويك_كونفيرت` | `click.types.Choice.convert` | دالة |
| `كليك_أنواع_تشويك_معلومات_قاموس` | `click.types.ChoiceInfoDict` | دالة |
| `كليك_أنواع_تشويك_نورماليز_تشويك` | `click.types.Choice.normalize_choice` | دالة |
| `كليك_أنواع_خيار_هيلب_يكسترا` | `click.types.OptionHelpExtra` | دالة |
| `كليك_أنواع_رقم_مدى_معلومات_قاموس` | `click.types.NumberRangeInfoDict` | دالة |
| `كليك_أنواع_صحيح_بارام_نوع` | `click.types.IntParamType` | دالة |
| `كليك_أنواع_صحيح_مدى` | `click.types.IntRange` | دالة |
| `كليك_أنواع_صف` | `click.types.Tuple` | دالة |
| `كليك_أنواع_صف_إلى_معلومات_قاموس` | `click.types.Tuple.to_info_dict` | دالة |
| `كليك_أنواع_صف_كونفيرت` | `click.types.Tuple.convert` | دالة |
| `كليك_أنواع_صف_معلومات_قاموس` | `click.types.TupleInfoDict` | دالة |
| `كليك_أنواع_عشري_بارام_نوع` | `click.types.FloatParamType` | دالة |
| `كليك_أنواع_عشري_مدى` | `click.types.FloatRange` | دالة |
| `كليك_أنواع_فونك_بارام_نوع` | `click.types.FuncParamType` | دالة |
| `كليك_أنواع_فونك_بارام_نوع_إلى_معلومات_قاموس` | `click.types.FuncParamType.to_info_dict` | دالة |
| `كليك_أنواع_فونك_بارام_نوع_كونفيرت` | `click.types.FuncParamType.convert` | دالة |
| `كليك_أنواع_فونك_بارام_نوع_معلومات_قاموس` | `click.types.FuncParamTypeInfoDict` | دالة |
| `كليك_أنواع_كومبوسيت_بارام_نوع` | `click.types.CompositeParamType` | دالة |
| `كليك_أنواع_كونفيرت_نوع` | `click.types.convert_type` | دالة |
| `كليك_أنواع_مسار` | `click.types.Path` | دالة |
| `كليك_أنواع_مسار_إلى_معلومات_قاموس` | `click.types.Path.to_info_dict` | دالة |
| `كليك_أنواع_مسار_شيل_كومبليت` | `click.types.Path.shell_complete` | دالة |
| `كليك_أنواع_مسار_كونفيرت` | `click.types.Path.convert` | دالة |
| `كليك_أنواع_مسار_كويرك_مسار_نتيجة` | `click.types.Path.coerce_path_result` | دالة |
| `كليك_أنواع_مسار_معلومات_قاموس` | `click.types.PathInfoDict` | دالة |
| `كليك_أنواع_ملف` | `click.types.File` | دالة |
| `كليك_أنواع_ملف_إلى_معلومات_قاموس` | `click.types.File.to_info_dict` | دالة |
| `كليك_أنواع_ملف_ريسولف_كسول_علم` | `click.types.File.resolve_lazy_flag` | دالة |
| `كليك_أنواع_ملف_شيل_كومبليت` | `click.types.File.shell_complete` | دالة |
| `كليك_أنواع_ملف_كونفيرت` | `click.types.File.convert` | دالة |
| `كليك_أنواع_ملف_معلومات_قاموس` | `click.types.FileInfoDict` | دالة |
| `كليك_أنواع_منطقي_بارام_نوع` | `click.types.BoolParamType` | دالة |
| `كليك_أنواع_منطقي_بارام_نوع_كونفيرت` | `click.types.BoolParamType.convert` | دالة |
| `كليك_أنواع_منطقي_بارام_نوع_نص_إلى_منطقي` | `click.types.BoolParamType.str_to_bool` | دالة |
| `كليك_أنواع_نص_بارام_نوع` | `click.types.StringParamType` | دالة |
| `كليك_أنواع_نص_بارام_نوع_كونفيرت` | `click.types.StringParamType.convert` | دالة |
| `كليك_أنواع_ونبروسيسيد_بارام_نوع` | `click.types.UnprocessedParamType` | دالة |
| `كليك_أنواع_ونبروسيسيد_بارام_نوع_كونفيرت` | `click.types.UnprocessedParamType.convert` | دالة |
| `كليك_تيرموي_امسح` | `click.termui.clear` | دالة |
| `كليك_تيرموي_باوس` | `click.termui.pause` | دالة |
| `كليك_تيرموي_بروجريسبار` | `click.termui.progressbar` | دالة |
| `كليك_تيرموي_برومبت` | `click.termui.prompt` | دالة |
| `كليك_تيرموي_جلب_باجير_ملف` | `click.termui.get_pager_file` | دالة |
| `كليك_تيرموي_جيتشار` | `click.termui.getchar` | دالة |
| `كليك_تيرموي_راو_تيرمينال` | `click.termui.raw_terminal` | دالة |
| `كليك_تيرموي_ستيل` | `click.termui.style` | دالة |
| `كليك_تيرموي_سيتشو` | `click.termui.secho` | دالة |
| `كليك_تيرموي_كونفيرم` | `click.termui.confirm` | دالة |
| `كليك_تيرموي_لاونتش` | `click.termui.launch` | دالة |
| `كليك_تيرموي_هيدين_برومبت_فونك` | `click.termui.hidden_prompt_func` | دالة |
| `كليك_تيرموي_ونستيل` | `click.termui.unstyle` | دالة |
| `كليك_تيرموي_يتشو_فيا_باجير` | `click.termui.echo_via_pager` | دالة |
| `كليك_تيرموي_يديت` | `click.termui.edit` | دالة |
| `كليك_جلوبالس_اسحب_كونتيكست` | `click.globals.pop_context` | دالة |
| `كليك_جلوبالس_بوش_كونتيكست` | `click.globals.push_context` | دالة |
| `كليك_جلوبالس_جلب_كورينت_كونتيكست` | `click.globals.get_current_context` | دالة |
| `كليك_جلوبالس_ريسولف_كولور_افتراضي` | `click.globals.resolve_color_default` | دالة |
| `كليك_ديكوراتورس_ارجومينت` | `click.decorators.argument` | دالة |
| `كليك_ديكوراتورس_باس_كونتيكست` | `click.decorators.pass_context` | دالة |
| `كليك_ديكوراتورس_باس_ميتا_مفتاح` | `click.decorators.pass_meta_key` | دالة |
| `كليك_ديكوراتورس_باس_وبج` | `click.decorators.pass_obj` | دالة |
| `كليك_ديكوراتورس_باسورد_خيار` | `click.decorators.password_option` | دالة |
| `كليك_ديكوراتورس_جمّع` | `click.decorators.group` | دالة |
| `كليك_ديكوراتورس_خيار` | `click.decorators.option` | دالة |
| `كليك_ديكوراتورس_فيرسيون_خيار` | `click.decorators.version_option` | دالة |
| `كليك_ديكوراتورس_كوماند` | `click.decorators.command` | دالة |
| `كليك_ديكوراتورس_كونفيرماتيون_خيار` | `click.decorators.confirmation_option` | دالة |
| `كليك_ديكوراتورس_ماك_باس_مزخرف` | `click.decorators.make_pass_decorator` | دالة |
| `كليك_ديكوراتورس_هيلب_خيار` | `click.decorators.help_option` | دالة |
| `كليك_شيل_كومبليتيون_أضف_كومبليتيون_كلاس` | `click.shell_completion.add_completion_class` | دالة |
| `كليك_شيل_كومبليتيون_باش_كومبليت` | `click.shell_completion.BashComplete` | دالة |
| `كليك_شيل_كومبليتيون_باش_كومبليت_جلب_كومبليتيون_ارجس` | `click.shell_completion.BashComplete.get_completion_args` | دالة |
| `كليك_شيل_كومبليتيون_باش_كومبليت_ساورك` | `click.shell_completion.BashComplete.source` | دالة |
| `كليك_شيل_كومبليتيون_باش_كومبليت_فورمات_كومبليتيون` | `click.shell_completion.BashComplete.format_completion` | دالة |
| `كليك_شيل_كومبليتيون_جلب_كومبليتيون_كلاس` | `click.shell_completion.get_completion_class` | دالة |
| `كليك_شيل_كومبليتيون_زش_كومبليت` | `click.shell_completion.ZshComplete` | دالة |
| `كليك_شيل_كومبليتيون_زش_كومبليت_جلب_كومبليتيون_ارجس` | `click.shell_completion.ZshComplete.get_completion_args` | دالة |
| `كليك_شيل_كومبليتيون_زش_كومبليت_فورمات_كومبليتيون` | `click.shell_completion.ZshComplete.format_completion` | دالة |
| `كليك_شيل_كومبليتيون_شيل_كومبليت` | `click.shell_completion.ShellComplete` | دالة |
| `كليك_شيل_كومبليتيون_شيل_كومبليت_2` | `click.shell_completion.shell_complete` | دالة |
| `كليك_شيل_كومبليتيون_شيل_كومبليت_جلب_كومبليتيون_ارجس` | `click.shell_completion.ShellComplete.get_completion_args` | دالة |
| `كليك_شيل_كومبليتيون_شيل_كومبليت_جلب_كومبليتيونس` | `click.shell_completion.ShellComplete.get_completions` | دالة |
| `كليك_شيل_كومبليتيون_شيل_كومبليت_ساورك` | `click.shell_completion.ShellComplete.source` | دالة |
| `كليك_شيل_كومبليتيون_شيل_كومبليت_ساورك_فارس` | `click.shell_completion.ShellComplete.source_vars` | دالة |
| `كليك_شيل_كومبليتيون_شيل_كومبليت_فورمات_كومبليتيون` | `click.shell_completion.ShellComplete.format_completion` | دالة |
| `كليك_شيل_كومبليتيون_شيل_كومبليت_كومبليت` | `click.shell_completion.ShellComplete.complete` | دالة |
| `كليك_شيل_كومبليتيون_فيش_كومبليت` | `click.shell_completion.FishComplete` | دالة |
| `كليك_شيل_كومبليتيون_فيش_كومبليت_جلب_كومبليتيون_ارجس` | `click.shell_completion.FishComplete.get_completion_args` | دالة |
| `كليك_شيل_كومبليتيون_فيش_كومبليت_فورمات_كومبليتيون` | `click.shell_completion.FishComplete.format_completion` | دالة |
| `كليك_شيل_كومبليتيون_قسّم_ارج_نص` | `click.shell_completion.split_arg_string` | دالة |
| `كليك_شيل_كومبليتيون_كومبليتيون_عنصر` | `click.shell_completion.CompletionItem` | دالة |
| `كليك_فورماتينج_اربط_خيارات` | `click.formatting.join_options` | دالة |
| `كليك_فورماتينج_تكرار_روس` | `click.formatting.iter_rows` | دالة |
| `كليك_فورماتينج_ميسور_تابل` | `click.formatting.measure_table` | دالة |
| `كليك_فورماتينج_هيلب_فورماتير` | `click.formatting.HelpFormatter` | دالة |
| `كليك_فورماتينج_هيلب_فورماتير_اكتب` | `click.formatting.HelpFormatter.write` | دالة |
| `كليك_فورماتينج_هيلب_فورماتير_اكتب_باراجراف` | `click.formatting.HelpFormatter.write_paragraph` | دالة |
| `كليك_فورماتينج_هيلب_فورماتير_اكتب_دل` | `click.formatting.HelpFormatter.write_dl` | دالة |
| `كليك_فورماتينج_هيلب_فورماتير_اكتب_نص` | `click.formatting.HelpFormatter.write_text` | دالة |
| `كليك_فورماتينج_هيلب_فورماتير_اكتب_هيدينج` | `click.formatting.HelpFormatter.write_heading` | دالة |
| `كليك_فورماتينج_هيلب_فورماتير_اكتب_وساج` | `click.formatting.HelpFormatter.write_usage` | دالة |
| `كليك_فورماتينج_هيلب_فورماتير_جيتفالوي` | `click.formatting.HelpFormatter.getvalue` | دالة |
| `كليك_فورماتينج_هيلب_فورماتير_ديدينت` | `click.formatting.HelpFormatter.dedent` | دالة |
| `كليك_فورماتينج_هيلب_فورماتير_سيكتيون` | `click.formatting.HelpFormatter.section` | دالة |
| `كليك_فورماتينج_هيلب_فورماتير_يندينت` | `click.formatting.HelpFormatter.indent` | دالة |
| `كليك_فورماتينج_هيلب_فورماتير_يندينتاتيون` | `click.formatting.HelpFormatter.indentation` | دالة |
| `كليك_فورماتينج_وراب_نص` | `click.formatting.wrap_text` | دالة |
| `كليك_كور_ارجومينت` | `click.core.Argument` | دالة |
| `كليك_كور_ارجومينت_أضف_إلى_بارسير` | `click.core.Argument.add_to_parser` | دالة |
| `كليك_كور_ارجومينت_جلب_خطأ_هينت` | `click.core.Argument.get_error_hint` | دالة |
| `كليك_كور_ارجومينت_جلب_وساج_بيسيس` | `click.core.Argument.get_usage_pieces` | دالة |
| `كليك_كور_ارجومينت_ماك_ميتافار` | `click.core.Argument.make_metavar` | دالة |
| `كليك_كور_اوجمينت_وساج_يرورس` | `click.core.augment_usage_errors` | دالة |
| `كليك_كور_باتش` | `click.core.batch` | دالة |
| `كليك_كور_باراميتير` | `click.core.Parameter` | دالة |
| `كليك_كور_باراميتير_أضف_إلى_بارسير` | `click.core.Parameter.add_to_parser` | دالة |
| `كليك_كور_باراميتير_إلى_معلومات_قاموس` | `click.core.Parameter.to_info_dict` | دالة |
| `كليك_كور_باراميتير_استهلك_قيمة` | `click.core.Parameter.consume_value` | دالة |
| `كليك_كور_باراميتير_بروسيس_قيمة` | `click.core.Parameter.process_value` | دالة |
| `كليك_كور_باراميتير_جلب_افتراضي` | `click.core.Parameter.get_default` | دالة |
| `كليك_كور_باراميتير_جلب_خطأ_هينت` | `click.core.Parameter.get_error_hint` | دالة |
| `كليك_كور_باراميتير_جلب_هيلب_ريكورد` | `click.core.Parameter.get_help_record` | دالة |
| `كليك_كور_باراميتير_جلب_وساج_بيسيس` | `click.core.Parameter.get_usage_pieces` | دالة |
| `كليك_كور_باراميتير_ريسولف_ينفار_قيمة` | `click.core.Parameter.resolve_envvar_value` | دالة |
| `كليك_كور_باراميتير_ساورك` | `click.core.ParameterSource` | دالة |
| `كليك_كور_باراميتير_شيل_كومبليت` | `click.core.Parameter.shell_complete` | دالة |
| `كليك_كور_باراميتير_قيمة_فروم_ينفار` | `click.core.Parameter.value_from_envvar` | دالة |
| `كليك_كور_باراميتير_قيمة_هل_ميسينج` | `click.core.Parameter.value_is_missing` | دالة |
| `كليك_كور_باراميتير_ماك_ميتافار` | `click.core.Parameter.make_metavar` | دالة |
| `كليك_كور_باراميتير_نوع_كاست_قيمة` | `click.core.Parameter.type_cast_value` | دالة |
| `كليك_كور_باراميتير_هاندل_بارس_نتيجة` | `click.core.Parameter.handle_parse_result` | دالة |
| `كليك_كور_تكرار_بارامس_فور_بروسيسينج` | `click.core.iter_params_for_processing` | دالة |
| `كليك_كور_جمّع` | `click.core.Group` | دالة |
| `كليك_كور_جمّع_أضف_كوماند` | `click.core.Group.add_command` | دالة |
| `كليك_كور_جمّع_إلى_معلومات_قاموس` | `click.core.Group.to_info_dict` | دالة |
| `كليك_كور_جمّع_بارس_ارجس` | `click.core.Group.parse_args` | دالة |
| `كليك_كور_جمّع_جلب_كوماند` | `click.core.Group.get_command` | دالة |
| `كليك_كور_جمّع_جمّع` | `click.core.Group.group` | دالة |
| `كليك_كور_جمّع_ريسولف_كوماند` | `click.core.Group.resolve_command` | دالة |
| `كليك_كور_جمّع_شيل_كومبليت` | `click.core.Group.shell_complete` | دالة |
| `كليك_كور_جمّع_فورمات_خيارات` | `click.core.Group.format_options` | دالة |
| `كليك_كور_جمّع_فورمات_كوماندس` | `click.core.Group.format_commands` | دالة |
| `كليك_كور_جمّع_قائمة_كوماندس` | `click.core.Group.list_commands` | دالة |
| `كليك_كور_جمّع_كوليكت_وساج_بيسيس` | `click.core.Group.collect_usage_pieces` | دالة |
| `كليك_كور_جمّع_كوماند` | `click.core.Group.command` | دالة |
| `كليك_كور_جمّع_نتيجة_رد_نداء` | `click.core.Group.result_callback` | دالة |
| `كليك_كور_جمّع_ينفوك` | `click.core.Group.invoke` | دالة |
| `كليك_كور_خيار` | `click.core.Option` | دالة |
| `كليك_كور_خيار_أضف_إلى_بارسير` | `click.core.Option.add_to_parser` | دالة |
| `كليك_كور_خيار_إلى_معلومات_قاموس` | `click.core.Option.to_info_dict` | دالة |
| `كليك_كور_خيار_استهلك_قيمة` | `click.core.Option.consume_value` | دالة |
| `كليك_كور_خيار_بروسيس_قيمة` | `click.core.Option.process_value` | دالة |
| `كليك_كور_خيار_برومبت_فور_قيمة` | `click.core.Option.prompt_for_value` | دالة |
| `كليك_كور_خيار_جلب_افتراضي` | `click.core.Option.get_default` | دالة |
| `كليك_كور_خيار_جلب_خطأ_هينت` | `click.core.Option.get_error_hint` | دالة |
| `كليك_كور_خيار_جلب_هيلب_ريكورد` | `click.core.Option.get_help_record` | دالة |
| `كليك_كور_خيار_جلب_هيلب_يكسترا` | `click.core.Option.get_help_extra` | دالة |
| `كليك_كور_خيار_ريسولف_ينفار_قيمة` | `click.core.Option.resolve_envvar_value` | دالة |
| `كليك_كور_خيار_قيمة_فروم_ينفار` | `click.core.Option.value_from_envvar` | دالة |
| `كليك_كور_كوماند` | `click.core.Command` | دالة |
| `كليك_كور_كوماند_إلى_معلومات_قاموس` | `click.core.Command.to_info_dict` | دالة |
| `كليك_كور_كوماند_بارس_ارجس` | `click.core.Command.parse_args` | دالة |
| `كليك_كور_كوماند_جلب_بارامس` | `click.core.Command.get_params` | دالة |
| `كليك_كور_كوماند_جلب_شورت_هيلب_نص` | `click.core.Command.get_short_help_str` | دالة |
| `كليك_كور_كوماند_جلب_هيلب` | `click.core.Command.get_help` | دالة |
| `كليك_كور_كوماند_جلب_هيلب_خيار` | `click.core.Command.get_help_option` | دالة |
| `كليك_كور_كوماند_جلب_هيلب_خيار_ناميس` | `click.core.Command.get_help_option_names` | دالة |
| `كليك_كور_كوماند_جلب_وساج` | `click.core.Command.get_usage` | دالة |
| `كليك_كور_كوماند_شيل_كومبليت` | `click.core.Command.shell_complete` | دالة |
| `كليك_كور_كوماند_فورمات_خيارات` | `click.core.Command.format_options` | دالة |
| `كليك_كور_كوماند_فورمات_هيلب` | `click.core.Command.format_help` | دالة |
| `كليك_كور_كوماند_فورمات_هيلب_نص` | `click.core.Command.format_help_text` | دالة |
| `كليك_كور_كوماند_فورمات_وساج` | `click.core.Command.format_usage` | دالة |
| `كليك_كور_كوماند_فورمات_يبيلوج` | `click.core.Command.format_epilog` | دالة |
| `كليك_كور_كوماند_كوليكت_وساج_بيسيس` | `click.core.Command.collect_usage_pieces` | دالة |
| `كليك_كور_كوماند_كوليكتيون` | `click.core.CommandCollection` | دالة |
| `كليك_كور_كوماند_كوليكتيون_أضف_ساورك` | `click.core.CommandCollection.add_source` | دالة |
| `كليك_كور_كوماند_كوليكتيون_جلب_كوماند` | `click.core.CommandCollection.get_command` | دالة |
| `كليك_كور_كوماند_كوليكتيون_قائمة_كوماندس` | `click.core.CommandCollection.list_commands` | دالة |
| `كليك_كور_كوماند_ماك_بارسير` | `click.core.Command.make_parser` | دالة |
| `كليك_كور_كوماند_ماك_كونتيكست` | `click.core.Command.make_context` | دالة |
| `كليك_كور_كوماند_مين` | `click.core.Command.main` | دالة |
| `كليك_كور_كوماند_ينفوك` | `click.core.Command.invoke` | دالة |
| `كليك_كور_كونتيكست` | `click.core.Context` | دالة |
| `كليك_كور_كونتيكست_أغلق` | `click.core.Context.close` | دالة |
| `كليك_كور_كونتيكست_إلى_معلومات_قاموس` | `click.core.Context.to_info_dict` | دالة |
| `كليك_كور_كونتيكست_ابورت` | `click.core.Context.abort` | دالة |
| `كليك_كور_كونتيكست_استدعاء_عند_أغلق` | `click.core.Context.call_on_close` | دالة |
| `كليك_كور_كونتيكست_جد_روت` | `click.core.Context.find_root` | دالة |
| `كليك_كور_كونتيكست_جد_وبجيكت` | `click.core.Context.find_object` | دالة |
| `كليك_كور_كونتيكست_جلب_باراميتير_ساورك` | `click.core.Context.get_parameter_source` | دالة |
| `كليك_كور_كونتيكست_جلب_هيلب` | `click.core.Context.get_help` | دالة |
| `كليك_كور_كونتيكست_جلب_وساج` | `click.core.Context.get_usage` | دالة |
| `كليك_كور_كونتيكست_سكوب` | `click.core.Context.scope` | دالة |
| `كليك_كور_كونتيكست_ضبط_باراميتير_ساورك` | `click.core.Context.set_parameter_source` | دالة |
| `كليك_كور_كونتيكست_فوروارد` | `click.core.Context.forward` | دالة |
| `كليك_كور_كونتيكست_فيل` | `click.core.Context.fail` | دالة |
| `كليك_كور_كونتيكست_لوكوب_افتراضي` | `click.core.Context.lookup_default` | دالة |
| `كليك_كور_كونتيكست_ماك_فورماتير` | `click.core.Context.make_formatter` | دالة |
| `كليك_كور_كونتيكست_ويث_ريساورك` | `click.core.Context.with_resource` | دالة |
| `كليك_كور_كونتيكست_يكسيت` | `click.core.Context.exit` | دالة |
| `كليك_كور_كونتيكست_ينسور_وبجيكت` | `click.core.Context.ensure_object` | دالة |
| `كليك_كور_كونتيكست_ينفوك` | `click.core.Context.invoke` | دالة |
| `كليك_وتيلس_افتح_ملف` | `click.utils.open_file` | دالة |
| `كليك_وتيلس_باسيفي_فلوش_غلاف` | `click.utils.PacifyFlushWrapper` | دالة |
| `كليك_وتيلس_باسيفي_فلوش_غلاف_فلوش` | `click.utils.PacifyFlushWrapper.flush` | دالة |
| `كليك_وتيلس_جلب_اب_دير` | `click.utils.get_app_dir` | دالة |
| `كليك_وتيلس_جلب_بيناري_تدفق` | `click.utils.get_binary_stream` | دالة |
| `كليك_وتيلس_جلب_نص_تدفق` | `click.utils.get_text_stream` | دالة |
| `كليك_وتيلس_سافيكال` | `click.utils.safecall` | دالة |
| `كليك_وتيلس_فورمات_فيلينام` | `click.utils.format_filename` | دالة |
| `كليك_وتيلس_كسول_ملف` | `click.utils.LazyFile` | دالة |
| `كليك_وتيلس_كسول_ملف_أغلق` | `click.utils.LazyFile.close` | دالة |
| `كليك_وتيلس_كسول_ملف_أغلق_ينتيليجينتلي` | `click.utils.LazyFile.close_intelligently` | دالة |
| `كليك_وتيلس_كسول_ملف_افتح` | `click.utils.LazyFile.open` | دالة |
| `كليك_وتيلس_كيب_افتح_ملف` | `click.utils.KeepOpenFile` | دالة |
| `كليك_وتيلس_ماك_افتراضي_شورت_هيلب` | `click.utils.make_default_short_help` | دالة |
| `كليك_وتيلس_ماك_نص` | `click.utils.make_str` | دالة |
| `كليك_وتيلس_يتشو` | `click.utils.echo` | دالة |
| `كليك_يكسيبتيونس_ابورت` | `click.exceptions.Abort` | دالة |
| `كليك_يكسيبتيونس_باد_ارجومينت_وساج` | `click.exceptions.BadArgumentUsage` | دالة |
| `كليك_يكسيبتيونس_باد_باراميتير` | `click.exceptions.BadParameter` | دالة |
| `كليك_يكسيبتيونس_باد_باراميتير_فورمات_ميساج` | `click.exceptions.BadParameter.format_message` | دالة |
| `كليك_يكسيبتيونس_باد_خيار_وساج` | `click.exceptions.BadOptionUsage` | دالة |
| `كليك_يكسيبتيونس_كليك_استثناء` | `click.exceptions.ClickException` | دالة |
| `كليك_يكسيبتيونس_كليك_استثناء_شو` | `click.exceptions.ClickException.show` | دالة |
| `كليك_يكسيبتيونس_كليك_استثناء_فورمات_ميساج` | `click.exceptions.ClickException.format_message` | دالة |
| `كليك_يكسيبتيونس_ملف_خطأ` | `click.exceptions.FileError` | دالة |
| `كليك_يكسيبتيونس_ملف_خطأ_فورمات_ميساج` | `click.exceptions.FileError.format_message` | دالة |
| `كليك_يكسيبتيونس_ميسينج_باراميتير` | `click.exceptions.MissingParameter` | دالة |
| `كليك_يكسيبتيونس_ميسينج_باراميتير_فورمات_ميساج` | `click.exceptions.MissingParameter.format_message` | دالة |
| `كليك_يكسيبتيونس_نو_ارجس_هل_هيلب_خطأ` | `click.exceptions.NoArgsIsHelpError` | دالة |
| `كليك_يكسيبتيونس_نو_ارجس_هل_هيلب_خطأ_شو` | `click.exceptions.NoArgsIsHelpError.show` | دالة |
| `كليك_يكسيبتيونس_نو_سوتش_خيار` | `click.exceptions.NoSuchOption` | دالة |
| `كليك_يكسيبتيونس_نو_سوتش_خيار_فورمات_ميساج` | `click.exceptions.NoSuchOption.format_message` | دالة |
| `كليك_يكسيبتيونس_نو_سوتش_كوماند` | `click.exceptions.NoSuchCommand` | دالة |
| `كليك_يكسيبتيونس_نو_سوتش_كوماند_فورمات_ميساج` | `click.exceptions.NoSuchCommand.format_message` | دالة |
| `كليك_يكسيبتيونس_وساج_خطأ` | `click.exceptions.UsageError` | دالة |
| `كليك_يكسيبتيونس_وساج_خطأ_شو` | `click.exceptions.UsageError.show` | دالة |
| `كليك_يكسيبتيونس_يكسيت` | `click.exceptions.Exit` | دالة |
| `كليك_كور_باراميتير_ساورك_افتراضي` | `click.core.ParameterSource.DEFAULT` | ثابت |
| `كليك_كور_باراميتير_ساورك_افتراضي_MAP` | `click.core.ParameterSource.DEFAULT_MAP` | ثابت |
| `كليك_كور_باراميتير_ساورك_برومبت` | `click.core.ParameterSource.PROMPT` | ثابت |
| `كليك_كور_باراميتير_ساورك_كوماندلين` | `click.core.ParameterSource.COMMANDLINE` | ثابت |
| `كليك_كور_باراميتير_ساورك_ينفيرونمينت` | `click.core.ParameterSource.ENVIRONMENT` | ثابت |
| `كليك_وتيلس_WIN` | `click.utils.WIN` | ثابت |
