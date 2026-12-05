# مكتبة nptdms للغة APL

مكتبة nptdms للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `nptdms`.

## التثبيت

```
عمار مكتبة تحميل nptdms
```

أو من داخل مشروعك:

```apl
استورد nptdms
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `nptdms`، فلازم تكون متسطبة:

```
pip install npTDMS
```

## الكلمات اللي بتضيفها

**235 عنصراً عربياً** (الدوال: 219، الثوابت: 16).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `نبتدمس_أساس_سيجمينت_أساس_بيانات_ريدير` | `nptdms.base_segment.BaseDataReader` | دالة |
| `نبتدمس_أساس_سيجمينت_أساس_بيانات_ريدير_اقرأ_بيانات_تشونكس` | `nptdms.base_segment.BaseDataReader.read_data_chunks` | دالة |
| `نبتدمس_أساس_سيجمينت_أساس_بيانات_ريدير_اقرأ_تشانيل_بيانات_تشونكس` | `nptdms.base_segment.BaseDataReader.read_channel_data_chunks` | دالة |
| `نبتدمس_أساس_سيجمينت_أساس_سيجمينت_وبجيكت` | `nptdms.base_segment.BaseSegmentObject` | دالة |
| `نبتدمس_أساس_سيجمينت_أساس_سيجمينت_وبجيكت_اقرأ_راو_بيانات_فهرس` | `nptdms.base_segment.BaseSegmentObject.read_raw_data_index` | دالة |
| `نبتدمس_أساس_سيجمينت_اقرأ_ينتيرليفيد_سيجمينت_بايتات` | `nptdms.base_segment.read_interleaved_segment_bytes` | دالة |
| `نبتدمس_أساس_سيجمينت_بيانات_مقطع_إلى_تشانيل_مقطع` | `nptdms.base_segment.data_chunk_to_channel_chunk` | دالة |
| `نبتدمس_أساس_سيجمينت_راو_بيانات_مقطع` | `nptdms.base_segment.RawDataChunk` | دالة |
| `نبتدمس_أساس_سيجمينت_راو_بيانات_مقطع_تشانيل_بيانات` | `nptdms.base_segment.RawDataChunk.channel_data` | دالة |
| `نبتدمس_أساس_سيجمينت_راو_بيانات_مقطع_سكالير_بيانات` | `nptdms.base_segment.RawDataChunk.scaler_data` | دالة |
| `نبتدمس_أساس_سيجمينت_راو_بيانات_مقطع_يمبتي` | `nptdms.base_segment.RawDataChunk.empty` | دالة |
| `نبتدمس_أساس_سيجمينت_راو_تشانيل_بيانات_مقطع` | `nptdms.base_segment.RawChannelDataChunk` | دالة |
| `نبتدمس_أساس_سيجمينت_راو_تشانيل_بيانات_مقطع_تشانيل_بيانات` | `nptdms.base_segment.RawChannelDataChunk.channel_data` | دالة |
| `نبتدمس_أساس_سيجمينت_راو_تشانيل_بيانات_مقطع_سكالير_بيانات` | `nptdms.base_segment.RawChannelDataChunk.scaler_data` | دالة |
| `نبتدمس_أساس_سيجمينت_راو_تشانيل_بيانات_مقطع_يمبتي` | `nptdms.base_segment.RawChannelDataChunk.empty` | دالة |
| `نبتدمس_أساس_سيجمينت_فرومفيل` | `nptdms.base_segment.fromfile` | دالة |
| `نبتدمس_أنواع_بايتات` | `nptdms.types.Bytes` | دالة |
| `نبتدمس_أنواع_بولين` | `nptdms.types.Boolean` | دالة |
| `نبتدمس_أنواع_بولين_اقرأ` | `nptdms.types.Boolean.read` | دالة |
| `نبتدمس_أنواع_تدس_بيانات_نوع` | `nptdms.types.tds_data_type` | دالة |
| `نبتدمس_أنواع_تدمس_نوع` | `nptdms.types.TdmsType` | دالة |
| `نبتدمس_أنواع_تدمس_نوع_اقرأ` | `nptdms.types.TdmsType.read` | دالة |
| `نبتدمس_أنواع_تدمس_نوع_اقرأ_قيم` | `nptdms.types.TdmsType.read_values` | دالة |
| `نبتدمس_أنواع_داق_مكس_راو_بيانات` | `nptdms.types.DaqMxRawData` | دالة |
| `نبتدمس_أنواع_داوبل_عشري` | `nptdms.types.DoubleFloat` | دالة |
| `نبتدمس_أنواع_داوبل_عشري_ويث_ونيت` | `nptdms.types.DoubleFloatWithUnit` | دالة |
| `نبتدمس_أنواع_ستروكت_نوع` | `nptdms.types.StructType` | دالة |
| `نبتدمس_أنواع_ستروكت_نوع_اقرأ` | `nptdms.types.StructType.read` | دالة |
| `نبتدمس_أنواع_ستروكت_نوع_فروم_بايتات` | `nptdms.types.StructType.from_bytes` | دالة |
| `نبتدمس_أنواع_سينجل_عشري` | `nptdms.types.SingleFloat` | دالة |
| `نبتدمس_أنواع_سينجل_عشري_ويث_ونيت` | `nptdms.types.SingleFloatWithUnit` | دالة |
| `نبتدمس_أنواع_صحيح_16` | `nptdms.types.Int16` | دالة |
| `نبتدمس_أنواع_صحيح_32` | `nptdms.types.Int32` | دالة |
| `نبتدمس_أنواع_صحيح_64` | `nptdms.types.Int64` | دالة |
| `نبتدمس_أنواع_صحيح_8` | `nptdms.types.Int8` | دالة |
| `نبتدمس_أنواع_فويد` | `nptdms.types.Void` | دالة |
| `نبتدمس_أنواع_كومبليكس_داوبل_عشري` | `nptdms.types.ComplexDoubleFloat` | دالة |
| `نبتدمس_أنواع_كومبليكس_سينجل_عشري` | `nptdms.types.ComplexSingleFloat` | دالة |
| `نبتدمس_أنواع_نص` | `nptdms.types.String` | دالة |
| `نبتدمس_أنواع_نص_اقرأ` | `nptdms.types.String.read` | دالة |
| `نبتدمس_أنواع_نص_اقرأ_قيم` | `nptdms.types.String.read_values` | دالة |
| `نبتدمس_أنواع_نص_ينكود` | `nptdms.types.String.encode` | دالة |
| `نبتدمس_أنواع_وقت_ستامب` | `nptdms.types.TimeStamp` | دالة |
| `نبتدمس_أنواع_وقت_ستامب_إلى_اري_بايتات` | `nptdms.types.TimeStamp.to_array_bytes` | دالة |
| `نبتدمس_أنواع_وقت_ستامب_اقرأ` | `nptdms.types.TimeStamp.read` | دالة |
| `نبتدمس_أنواع_وقت_ستامب_فروم_بايتات` | `nptdms.types.TimeStamp.from_bytes` | دالة |
| `نبتدمس_أنواع_وينت_16` | `nptdms.types.Uint16` | دالة |
| `نبتدمس_أنواع_وينت_32` | `nptdms.types.Uint32` | دالة |
| `نبتدمس_أنواع_وينت_64` | `nptdms.types.Uint64` | دالة |
| `نبتدمس_أنواع_وينت_8` | `nptdms.types.Uint8` | دالة |
| `نبتدمس_أنواع_يكستينديد_عشري` | `nptdms.types.ExtendedFloat` | دالة |
| `نبتدمس_أنواع_يكستينديد_عشري_ويث_ونيت` | `nptdms.types.ExtendedFloatWithUnit` | دالة |
| `نبتدمس_بيت_رانجيس_ميرج_بيت_رانجيس` | `nptdms.byte_ranges.merge_byte_ranges` | دالة |
| `نبتدمس_بيت_رانجيس_يكستراكت_سيجمينتس` | `nptdms.byte_ranges.extract_segments` | دالة |
| `نبتدمس_تدمس_بيانات_مقطع` | `nptdms.tdms.DataChunk` | دالة |
| `نبتدمس_تدمس_بيانات_مقطع_جراوبس` | `nptdms.tdms.DataChunk.groups` | دالة |
| `نبتدمس_تدمس_تدمس_تشانيل` | `nptdms.tdms.TdmsChannel` | دالة |
| `نبتدمس_تدمس_تدمس_تشانيل_اس_داتافرام` | `nptdms.tdms.TdmsChannel.as_dataframe` | دالة |
| `نبتدمس_تدمس_تدمس_تشانيل_اقرأ_بيانات` | `nptdms.tdms.TdmsChannel.read_data` | دالة |
| `نبتدمس_تدمس_تدمس_تشانيل_بيانات_تشونكس` | `nptdms.tdms.TdmsChannel.data_chunks` | دالة |
| `نبتدمس_تدمس_تدمس_تشانيل_بيت_رانجيس` | `nptdms.tdms.TdmsChannel.byte_ranges` | دالة |
| `نبتدمس_تدمس_تدمس_تشانيل_وقت_تراك` | `nptdms.tdms.TdmsChannel.time_track` | دالة |
| `نبتدمس_تدمس_تدمس_جمّع` | `nptdms.tdms.TdmsGroup` | دالة |
| `نبتدمس_تدمس_تدمس_جمّع_اس_داتافرام` | `nptdms.tdms.TdmsGroup.as_dataframe` | دالة |
| `نبتدمس_تدمس_تدمس_جمّع_بيت_رانجيس` | `nptdms.tdms.TdmsGroup.byte_ranges` | دالة |
| `نبتدمس_تدمس_تدمس_جمّع_تشانيلس` | `nptdms.tdms.TdmsGroup.channels` | دالة |
| `نبتدمس_تدمس_تدمس_ملف` | `nptdms.tdms.TdmsFile` | دالة |
| `نبتدمس_تدمس_تدمس_ملف_أغلق` | `nptdms.tdms.TdmsFile.close` | دالة |
| `نبتدمس_تدمس_تدمس_ملف_اس_داتافرام` | `nptdms.tdms.TdmsFile.as_dataframe` | دالة |
| `نبتدمس_تدمس_تدمس_ملف_اس_هدف` | `nptdms.tdms.TdmsFile.as_hdf` | دالة |
| `نبتدمس_تدمس_تدمس_ملف_افتح` | `nptdms.tdms.TdmsFile.open` | دالة |
| `نبتدمس_تدمس_تدمس_ملف_اقرأ` | `nptdms.tdms.TdmsFile.read` | دالة |
| `نبتدمس_تدمس_تدمس_ملف_اقرأ_ميتاداتا` | `nptdms.tdms.TdmsFile.read_metadata` | دالة |
| `نبتدمس_تدمس_تدمس_ملف_بيانات_تشونكس` | `nptdms.tdms.TdmsFile.data_chunks` | دالة |
| `نبتدمس_تدمس_تدمس_ملف_بيت_رانجيس` | `nptdms.tdms.TdmsFile.byte_ranges` | دالة |
| `نبتدمس_تدمس_تدمس_ملف_جراوبس` | `nptdms.tdms.TdmsFile.groups` | دالة |
| `نبتدمس_تدمس_تشانيل_بيانات_مقطع` | `nptdms.tdms.ChannelDataChunk` | دالة |
| `نبتدمس_تدمس_تشانيل_سيجمينت_ستاتوس` | `nptdms.tdms.ChannelSegmentStatus` | دالة |
| `نبتدمس_تدمس_جمّع_بيانات_مقطع` | `nptdms.tdms.GroupDataChunk` | دالة |
| `نبتدمس_تدمس_جمّع_بيانات_مقطع_تشانيلس` | `nptdms.tdms.GroupDataChunk.channels` | دالة |
| `نبتدمس_تدمس_سيجمينت_اقرأ_بروبيرتي` | `nptdms.tdms_segment.read_property` | دالة |
| `نبتدمس_تدمس_سيجمينت_تدمس_سيجمينت` | `nptdms.tdms_segment.TdmsSegment` | دالة |
| `نبتدمس_تدمس_سيجمينت_تدمس_سيجمينت_اقرأ_راو_بيانات` | `nptdms.tdms_segment.TdmsSegment.read_raw_data` | دالة |
| `نبتدمس_تدمس_سيجمينت_تدمس_سيجمينت_اقرأ_راو_بيانات_فور_تشانيل` | `nptdms.tdms_segment.TdmsSegment.read_raw_data_for_channel` | دالة |
| `نبتدمس_تدمس_سيجمينت_تدمس_سيجمينت_اقرأ_سيجمينت_وبجيكتس` | `nptdms.tdms_segment.TdmsSegment.read_segment_objects` | دالة |
| `نبتدمس_تدمس_سيجمينت_تدمس_سيجمينت_جلب_سيجمينت_وبجيكت` | `nptdms.tdms_segment.TdmsSegment.get_segment_object` | دالة |
| `نبتدمس_تدمس_سيجمينت_تدمس_سيجمينت_وبجيكت` | `nptdms.tdms_segment.TdmsSegmentObject` | دالة |
| `نبتدمس_تدمس_سيجمينت_تدمس_سيجمينت_وبجيكت_اقرأ_راو_بيانات_فهرس` | `nptdms.tdms_segment.TdmsSegmentObject.read_raw_data_index` | دالة |
| `نبتدمس_تدمس_سيجمينت_تدمس_سيجمينت_وبجيكت_اقرأ_قيم` | `nptdms.tdms_segment.TdmsSegmentObject.read_values` | دالة |
| `نبتدمس_تدمس_سيجمينت_تدمس_سيجمينت_وبجيكت_جديد_سيجمينت_بيانات` | `nptdms.tdms_segment.TdmsSegmentObject.new_segment_data` | دالة |
| `نبتدمس_تدمس_سيجمينت_سيجمينت_فهرس_ذاكرة_مؤقتة` | `nptdms.tdms_segment.SegmentIndexCache` | دالة |
| `نبتدمس_تدمس_سيجمينت_سيجمينت_فهرس_ذاكرة_مؤقتة_جلب_فهرس` | `nptdms.tdms_segment.SegmentIndexCache.get_index` | دالة |
| `نبتدمس_تدمس_سيجمينت_كونتيجواوس_بيانات_ريدير` | `nptdms.tdms_segment.ContiguousDataReader` | دالة |
| `نبتدمس_تدمس_سيجمينت_وبجيكت_قائمة_مفتاح` | `nptdms.tdms_segment.ObjectListKey` | دالة |
| `نبتدمس_تدمس_سيجمينت_ينتيرليفيد_بيانات_ريدير` | `nptdms.tdms_segment.InterleavedDataReader` | دالة |
| `نبتدمس_تدمس_سيجمينت_ينتيرليفيد_بيانات_ريدير_اقرأ_بيانات_تشونكس` | `nptdms.tdms_segment.InterleavedDataReader.read_data_chunks` | دالة |
| `نبتدمس_تدمس_سيجمينت_ينتيرليفيد_بيانات_ريدير_اقرأ_تشانيل_بيانات_تشونكس` | `nptdms.tdms_segment.InterleavedDataReader.read_channel_data_chunks` | دالة |
| `نبتدمس_تدمس_ملف_ستاتوس` | `nptdms.tdms.FileStatus` | دالة |
| `نبتدمس_تدمسينفو_تدمسينفو` | `nptdms.tdmsinfo.tdmsinfo` | دالة |
| `نبتدمس_تدمسينفو_ديسبلي` | `nptdms.tdmsinfo.display` | دالة |
| `نبتدمس_تدمسينفو_ديسبلي_بروبيرتيس` | `nptdms.tdmsinfo.display_properties` | دالة |
| `نبتدمس_تدمسينفو_مين` | `nptdms.tdmsinfo.main` | دالة |
| `نبتدمس_تشانيل_بيانات_تيميستامب_بيانات_ريسيفير` | `nptdms.channel_data.TimestampDataReceiver` | دالة |
| `نبتدمس_تشانيل_بيانات_تيميستامب_بيانات_ريسيفير_ألحق_بيانات` | `nptdms.channel_data.TimestampDataReceiver.append_data` | دالة |
| `نبتدمس_تشانيل_بيانات_جلب_بيانات_ريسيفير` | `nptdms.channel_data.get_data_receiver` | دالة |
| `نبتدمس_تشانيل_بيانات_داقمكس_بيانات_ريسيفير` | `nptdms.channel_data.DaqmxDataReceiver` | دالة |
| `نبتدمس_تشانيل_بيانات_داقمكس_بيانات_ريسيفير_ألحق_سكالير_بيانات` | `nptdms.channel_data.DaqmxDataReceiver.append_scaler_data` | دالة |
| `نبتدمس_تشانيل_بيانات_راو_بيانات_شريحة` | `nptdms.channel_data.RawDataSlice` | دالة |
| `نبتدمس_تشانيل_بيانات_شريحة_راو_بيانات` | `nptdms.channel_data.slice_raw_data` | دالة |
| `نبتدمس_تشانيل_بيانات_قائمة_بيانات_ريسيفير` | `nptdms.channel_data.ListDataReceiver` | دالة |
| `نبتدمس_تشانيل_بيانات_قائمة_بيانات_ريسيفير_ألحق_بيانات` | `nptdms.channel_data.ListDataReceiver.append_data` | دالة |
| `نبتدمس_تشانيل_بيانات_نومبي_بيانات_ريسيفير` | `nptdms.channel_data.NumpyDataReceiver` | دالة |
| `نبتدمس_تشانيل_بيانات_نومبي_بيانات_ريسيفير_ألحق_بيانات` | `nptdms.channel_data.NumpyDataReceiver.append_data` | دالة |
| `نبتدمس_تيميستامب_تدمس_تيميستامب` | `nptdms.timestamp.TdmsTimestamp` | دالة |
| `نبتدمس_تيميستامب_تدمس_تيميستامب_اس_تاريخ_ووقت` | `nptdms.timestamp.TdmsTimestamp.as_datetime` | دالة |
| `نبتدمس_تيميستامب_تدمس_تيميستامب_اس_تاريخ_ووقت_64` | `nptdms.timestamp.TdmsTimestamp.as_datetime64` | دالة |
| `نبتدمس_تيميستامب_تيميستامب_اري` | `nptdms.timestamp.TimestampArray` | دالة |
| `نبتدمس_تيميستامب_تيميستامب_اري_اس_تاريخ_ووقت_64` | `nptdms.timestamp.TimestampArray.as_datetime64` | دالة |
| `نبتدمس_ثيرموكاوبليس_ثيرموكاوبل` | `nptdms.thermocouples.Thermocouple` | دالة |
| `نبتدمس_ثيرموكاوبليس_ثيرموكاوبل_سيلسيوس_إلى_مف` | `nptdms.thermocouples.Thermocouple.celsius_to_mv` | دالة |
| `نبتدمس_ثيرموكاوبليس_ثيرموكاوبل_مف_إلى_سيلسيوس` | `nptdms.thermocouples.Thermocouple.mv_to_celsius` | دالة |
| `نبتدمس_ثيرموكاوبليس_كثير_حدود` | `nptdms.thermocouples.Polynomial` | دالة |
| `نبتدمس_ثيرموكاوبليس_كثير_حدود_ابلي` | `nptdms.thermocouples.Polynomial.apply` | دالة |
| `نبتدمس_ثيرموكاوبليس_كثير_حدود_ويثين_مدى` | `nptdms.thermocouples.Polynomial.within_range` | دالة |
| `نبتدمس_ثيرموكاوبليس_مدى` | `nptdms.thermocouples.Range` | دالة |
| `نبتدمس_ثيرموكاوبليس_مدى_ويثين_مدى` | `nptdms.thermocouples.Range.within_range` | دالة |
| `نبتدمس_داقمكس_جلب_بوفير_ديمينسيونس` | `nptdms.daqmx.get_buffer_dimensions` | دالة |
| `نبتدمس_داقمكس_جلب_داقمكس_فينال_مقطع_لينجثس` | `nptdms.daqmx.get_daqmx_final_chunk_lengths` | دالة |
| `نبتدمس_داقمكس_جلب_داقمكس_مقطع_حجم` | `nptdms.daqmx.get_daqmx_chunk_size` | دالة |
| `نبتدمس_داقمكس_داق_مكس_سكالير` | `nptdms.daqmx.DaqMxScaler` | دالة |
| `نبتدمس_داقمكس_داق_مكس_سكالير_بوستبروسيس_بيانات` | `nptdms.daqmx.DaqMxScaler.postprocess_data` | دالة |
| `نبتدمس_داقمكس_داق_مكس_سكالير_بيت_وفسيت` | `nptdms.daqmx.DaqMxScaler.byte_offset` | دالة |
| `نبتدمس_داقمكس_داق_مكس_ميتاداتا` | `nptdms.daqmx.DaqMxMetadata` | دالة |
| `نبتدمس_داقمكس_داقمكس_بيانات_ريدير` | `nptdms.daqmx.DaqmxDataReader` | دالة |
| `نبتدمس_داقمكس_داقمكس_سيجمينت_وبجيكت` | `nptdms.daqmx.DaqmxSegmentObject` | دالة |
| `نبتدمس_داقمكس_داقمكس_سيجمينت_وبجيكت_اقرأ_راو_بيانات_فهرس` | `nptdms.daqmx.DaqmxSegmentObject.read_raw_data_index` | دالة |
| `نبتدمس_داقمكس_ديجيتال_سطر_سكالير` | `nptdms.daqmx.DigitalLineScaler` | دالة |
| `نبتدمس_داقمكس_ديجيتال_سطر_سكالير_بوستبروسيس_بيانات` | `nptdms.daqmx.DigitalLineScaler.postprocess_data` | دالة |
| `نبتدمس_داقمكس_ديجيتال_سطر_سكالير_بيت_وفسيت` | `nptdms.daqmx.DigitalLineScaler.byte_offset` | دالة |
| `نبتدمس_ريدير_تدمس_ريدير` | `nptdms.reader.TdmsReader` | دالة |
| `نبتدمس_ريدير_تدمس_ريدير_أغلق` | `nptdms.reader.TdmsReader.close` | دالة |
| `نبتدمس_ريدير_تدمس_ريدير_اقرأ_تشانيل_مقطع_فور_فهرس` | `nptdms.reader.TdmsReader.read_channel_chunk_for_index` | دالة |
| `نبتدمس_ريدير_تدمس_ريدير_اقرأ_راو_بيانات` | `nptdms.reader.TdmsReader.read_raw_data` | دالة |
| `نبتدمس_ريدير_تدمس_ريدير_اقرأ_راو_بيانات_فور_تشانيل` | `nptdms.reader.TdmsReader.read_raw_data_for_channel` | دالة |
| `نبتدمس_ريدير_تدمس_ريدير_اقرأ_ميتاداتا` | `nptdms.reader.TdmsReader.read_metadata` | دالة |
| `نبتدمس_ريدير_تدمس_ريدير_جلب_بيت_رانجيس` | `nptdms.reader.TdmsReader.get_byte_ranges` | دالة |
| `نبتدمس_ريدير_تدمس_ريدير_هل_فهرس_ملف_فقط` | `nptdms.reader.TdmsReader.is_index_file_only` | دالة |
| `نبتدمس_ريدير_وبجيكت_ميتاداتا` | `nptdms.reader.ObjectMetadata` | دالة |
| `نبتدمس_سجل_سجل_ماناجير` | `nptdms.log.LogManager` | دالة |
| `نبتدمس_سجل_سجل_ماناجير_جلب_لوجير` | `nptdms.log.LogManager.get_logger` | دالة |
| `نبتدمس_سجل_سجل_ماناجير_ضبط_ليفيل` | `nptdms.log.LogManager.set_level` | دالة |
| `نبتدمس_سكالينج_أضف_سكالينج` | `nptdms.scaling.AddScaling` | دالة |
| `نبتدمس_سكالينج_أضف_سكالينج_سكال` | `nptdms.scaling.AddScaling.scale` | دالة |
| `نبتدمس_سكالينج_أضف_سكالينج_فروم_بروبيرتيس` | `nptdms.scaling.AddScaling.from_properties` | دالة |
| `نبتدمس_سكالينج_تابل_سكالينج` | `nptdms.scaling.TableScaling` | دالة |
| `نبتدمس_سكالينج_تابل_سكالينج_سكال` | `nptdms.scaling.TableScaling.scale` | دالة |
| `نبتدمس_سكالينج_تابل_سكالينج_فروم_بروبيرتيس` | `nptdms.scaling.TableScaling.from_properties` | دالة |
| `نبتدمس_سكالينج_ثيرموكاوبل_سكالينج` | `nptdms.scaling.ThermocoupleScaling` | دالة |
| `نبتدمس_سكالينج_ثيرموكاوبل_سكالينج_سكال` | `nptdms.scaling.ThermocoupleScaling.scale` | دالة |
| `نبتدمس_سكالينج_ثيرموكاوبل_سكالينج_فروم_بروبيرتيس` | `nptdms.scaling.ThermocoupleScaling.from_properties` | دالة |
| `نبتدمس_سكالينج_ثيرميستور_سكالينج` | `nptdms.scaling.ThermistorScaling` | دالة |
| `نبتدمس_سكالينج_ثيرميستور_سكالينج_سكال` | `nptdms.scaling.ThermistorScaling.scale` | دالة |
| `نبتدمس_سكالينج_ثيرميستور_سكالينج_فروم_بروبيرتيس` | `nptdms.scaling.ThermistorScaling.from_properties` | دالة |
| `نبتدمس_سكالينج_جلب_سكالينج` | `nptdms.scaling.get_scaling` | دالة |
| `نبتدمس_سكالينج_داق_مكس_سكالير_سكالينج` | `nptdms.scaling.DaqMxScalerScaling` | دالة |
| `نبتدمس_سكالينج_داق_مكس_سكالير_سكالينج_سكال_داقمكس` | `nptdms.scaling.DaqMxScalerScaling.scale_daqmx` | دالة |
| `نبتدمس_سكالينج_رتد_سكالينج` | `nptdms.scaling.RtdScaling` | دالة |
| `نبتدمس_سكالينج_رتد_سكالينج_سكال` | `nptdms.scaling.RtdScaling.scale` | دالة |
| `نبتدمس_سكالينج_رتد_سكالينج_فروم_بروبيرتيس` | `nptdms.scaling.RtdScaling.from_properties` | دالة |
| `نبتدمس_سكالينج_سترين_سكالينج` | `nptdms.scaling.StrainScaling` | دالة |
| `نبتدمس_سكالينج_سترين_سكالينج_سكال` | `nptdms.scaling.StrainScaling.scale` | دالة |
| `نبتدمس_سكالينج_سترين_سكالينج_فروم_بروبيرتيس` | `nptdms.scaling.StrainScaling.from_properties` | دالة |
| `نبتدمس_سكالينج_سوبتراكت_سكالينج` | `nptdms.scaling.SubtractScaling` | دالة |
| `نبتدمس_سكالينج_سوبتراكت_سكالينج_سكال` | `nptdms.scaling.SubtractScaling.scale` | دالة |
| `نبتدمس_سكالينج_سوبتراكت_سكالينج_فروم_بروبيرتيس` | `nptdms.scaling.SubtractScaling.from_properties` | دالة |
| `نبتدمس_سكالينج_كثير_حدود_سكالينج` | `nptdms.scaling.PolynomialScaling` | دالة |
| `نبتدمس_سكالينج_كثير_حدود_سكالينج_سكال` | `nptdms.scaling.PolynomialScaling.scale` | دالة |
| `نبتدمس_سكالينج_كثير_حدود_سكالينج_فروم_بروبيرتيس` | `nptdms.scaling.PolynomialScaling.from_properties` | دالة |
| `نبتدمس_سكالينج_لينير_سكالينج` | `nptdms.scaling.LinearScaling` | دالة |
| `نبتدمس_سكالينج_لينير_سكالينج_سكال` | `nptdms.scaling.LinearScaling.scale` | دالة |
| `نبتدمس_سكالينج_لينير_سكالينج_فروم_بروبيرتيس` | `nptdms.scaling.LinearScaling.from_properties` | دالة |
| `نبتدمس_سكالينج_مولتي_سكالينج` | `nptdms.scaling.MultiScaling` | دالة |
| `نبتدمس_سكالينج_مولتي_سكالينج_جلب_دتيب` | `nptdms.scaling.MultiScaling.get_dtype` | دالة |
| `نبتدمس_سكالينج_مولتي_سكالينج_سكال` | `nptdms.scaling.MultiScaling.scale` | دالة |
| `نبتدمس_سكالينج_نو_وب_سكالينج` | `nptdms.scaling.NoOpScaling` | دالة |
| `نبتدمس_سكالينج_نو_وب_سكالينج_سكال` | `nptdms.scaling.NoOpScaling.scale` | دالة |
| `نبتدمس_سكالينج_نو_وب_سكالينج_فروم_بروبيرتيس` | `nptdms.scaling.NoOpScaling.from_properties` | دالة |
| `نبتدمس_كومون_وبجيكت_مسار` | `nptdms.common.ObjectPath` | دالة |
| `نبتدمس_كومون_وبجيكت_مسار_جمّع_مسار` | `nptdms.common.ObjectPath.group_path` | دالة |
| `نبتدمس_كومون_وبجيكت_مسار_فروم_نص` | `nptdms.common.ObjectPath.from_string` | دالة |
| `نبتدمس_وتيلس_تيمير` | `nptdms.utils.Timer` | دالة |
| `نبتدمس_وتيلس_مخزّن_بروبيرتي` | `nptdms.utils.cached_property` | دالة |
| `نبتدمس_وريتير_إلى_صحيح_بروبيرتي_قيمة` | `nptdms.writer.to_int_property_value` | دالة |
| `نبتدمس_وريتير_إلى_ملف` | `nptdms.writer.to_file` | دالة |
| `نبتدمس_وريتير_اقرأ_بروبيرتيس_قاموس` | `nptdms.writer.read_properties_dict` | دالة |
| `نبتدمس_وريتير_اكتب_بيانات` | `nptdms.writer.write_data` | دالة |
| `نبتدمس_وريتير_اكتب_قيم` | `nptdms.writer.write_values` | دالة |
| `نبتدمس_وريتير_اكتب_نص_قيم` | `nptdms.writer.write_string_values` | دالة |
| `نبتدمس_وريتير_تدمس_سيجمينت` | `nptdms.writer.TdmsSegment` | دالة |
| `نبتدمس_وريتير_تدمس_سيجمينت_اكتب` | `nptdms.writer.TdmsSegment.write` | دالة |
| `نبتدمس_وريتير_تدمس_سيجمينت_راو_بيانات_فهرس` | `nptdms.writer.TdmsSegment.raw_data_index` | دالة |
| `نبتدمس_وريتير_تدمس_سيجمينت_ليدين` | `nptdms.writer.TdmsSegment.leadin` | دالة |
| `نبتدمس_وريتير_تدمس_سيجمينت_ميتاداتا` | `nptdms.writer.TdmsSegment.metadata` | دالة |
| `نبتدمس_وريتير_تدمس_وبجيكت` | `nptdms.writer.TdmsObject` | دالة |
| `نبتدمس_وريتير_تدمس_وبجيكت_مسار` | `nptdms.writer.TdmsObject.path` | دالة |
| `نبتدمس_وريتير_تدمس_وبجيكت_وبجيكت_مسار` | `nptdms.writer.TdmsObject.object_path` | دالة |
| `نبتدمس_وريتير_تدمس_وريتير` | `nptdms.writer.TdmsWriter` | دالة |
| `نبتدمس_وريتير_تدمس_وريتير_أغلق` | `nptdms.writer.TdmsWriter.close` | دالة |
| `نبتدمس_وريتير_تدمس_وريتير_افتح` | `nptdms.writer.TdmsWriter.open` | دالة |
| `نبتدمس_وريتير_تدمس_وريتير_اكتب_سيجمينت` | `nptdms.writer.TdmsWriter.write_segment` | دالة |
| `نبتدمس_وريتير_تدمس_وريتير_ديفراجمينت` | `nptdms.writer.TdmsWriter.defragment` | دالة |
| `نبتدمس_وريتير_تشانيل_وبجيكت` | `nptdms.writer.ChannelObject` | دالة |
| `نبتدمس_وريتير_جمّع_وبجيكت` | `nptdms.writer.GroupObject` | دالة |
| `نبتدمس_وريتير_روت_وبجيكت` | `nptdms.writer.RootObject` | دالة |
| `نبتدمس_وريتير_وبجيكت_بيانات_حجم` | `nptdms.writer.object_data_size` | دالة |
| `نبتدمس_يكسبورت_بانداس_يكسبورت_فروم_تدمس_ملف` | `nptdms.export.pandas_export.from_tdms_file` | دالة |
| `نبتدمس_يكسبورت_بانداس_يكسبورت_فروم_تشانيل` | `nptdms.export.pandas_export.from_channel` | دالة |
| `نبتدمس_يكسبورت_بانداس_يكسبورت_فروم_جمّع` | `nptdms.export.pandas_export.from_group` | دالة |
| `نبتدمس_يكسبورت_هدف_يكسبورت_فروم_تدمس_ملف` | `nptdms.export.hdf_export.from_tdms_file` | دالة |
| `نبتدمس_تدمس_سيجمينت_RAW_DATA_INDEX_NO_DATA` | `nptdms.tdms_segment.RAW_DATA_INDEX_NO_DATA` | ثابت |
| `نبتدمس_تدمس_سيجمينت_RAW_DATA_INDEX_مطابقات_بريفياوس` | `nptdms.tdms_segment.RAW_DATA_INDEX_MATCHES_PREVIOUS` | ثابت |
| `نبتدمس_تدمس_سيجمينت_ديجيتال_LINE_سكالير` | `nptdms.tdms_segment.DIGITAL_LINE_SCALER` | ثابت |
| `نبتدمس_تدمس_سيجمينت_فورمات_تشانجينج_سكالير` | `nptdms.tdms_segment.FORMAT_CHANGING_SCALER` | ثابت |
| `نبتدمس_داقمكس_ديجيتال_LINE_سكالير` | `nptdms.daqmx.DIGITAL_LINE_SCALER` | ثابت |
| `نبتدمس_داقمكس_فورمات_تشانجينج_سكالير` | `nptdms.daqmx.FORMAT_CHANGING_SCALER` | ثابت |
| `نبتدمس_سكالينج_RAW_DATA_INPUT_ساورك` | `nptdms.scaling.RAW_DATA_INPUT_SOURCE` | ثابت |
| `نبتدمس_سكالينج_سترين_سكالينج_FULL_بريدج_1` | `nptdms.scaling.StrainScaling.FULL_BRIDGE_1` | ثابت |
| `نبتدمس_سكالينج_سترين_سكالينج_FULL_بريدج_2` | `nptdms.scaling.StrainScaling.FULL_BRIDGE_2` | ثابت |
| `نبتدمس_سكالينج_سترين_سكالينج_FULL_بريدج_3` | `nptdms.scaling.StrainScaling.FULL_BRIDGE_3` | ثابت |
| `نبتدمس_سكالينج_سترين_سكالينج_HALF_بريدج_1` | `nptdms.scaling.StrainScaling.HALF_BRIDGE_1` | ثابت |
| `نبتدمس_سكالينج_سترين_سكالينج_HALF_بريدج_2` | `nptdms.scaling.StrainScaling.HALF_BRIDGE_2` | ثابت |
| `نبتدمس_سكالينج_سترين_سكالينج_كوارتير_بريدج_1` | `nptdms.scaling.StrainScaling.QUARTER_BRIDGE_1` | ثابت |
| `نبتدمس_سكالينج_سترين_سكالينج_كوارتير_بريدج_2` | `nptdms.scaling.StrainScaling.QUARTER_BRIDGE_2` | ثابت |
| `نبتدمس_سكالينج_فولتاج_يكسيتاتيون` | `nptdms.scaling.VOLTAGE_EXCITATION` | ثابت |
| `نبتدمس_سكالينج_كورينت_يكسيتاتيون` | `nptdms.scaling.CURRENT_EXCITATION` | ثابت |
