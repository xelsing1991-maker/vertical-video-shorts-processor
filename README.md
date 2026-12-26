# Vertical Video Shorts Processor

[process_videos.py](process_videos.py) обрабатывает папку роликов с помощью FFmpeg. В стандартной конфигурации результат имеет размер 720×1280 и длительность до 58 секунд. Длинные видео ускоряются целиком вместе со звуком.

## Установка

Python 3.10+ и программы `ffmpeg` и `ffprobe` в `PATH`. Сторонних пакетов Python нет. [Сборки FFmpeg для Windows](https://ffmpeg.org/download.html). Команды для PowerShell в Windows. Если скачали ZIP, распакуйте его и начните с `python -m venv .venv` в папке проекта.

```powershell
git clone https://github.com/xelsing1991-maker/vertical-video-shorts-processor.git
cd vertical-video-shorts-processor
python -m venv .venv
```

## Первый ролик

1. В папке проекта создайте `videos/input` и поместите в неё, например, `clip.mp4`.
2. При необходимости измените [config.json](config.json). Скрипт ищет его рядом с собой, а относительные пути к видео отсчитывает от рабочей папки.
3. Выполните команду и откройте `videos/output/short_clip.mp4`.

```powershell
.\.venv\Scripts\python.exe process_videos.py
```

## Что меняет конфигурация

| Параметр | По умолчанию | Как используется |
| --- | --- | --- |
| `input_folder`, `output_folder` | `videos/input`, `videos/output` | Папки создаются при запуске |
| `max_duration` | 58 секунд | Ролик на 116 секунд ускорится вдвое. Ролик на 30 секунд сохранит длительность |
| `target_resolution.width` и `height` | 720 и 1280 | Пропорциональное масштабирование и обрезка по центру |
| `video_settings.codec` | `libx264` | В коде заданы `medium` и CRF 23 |
| `audio_settings.codec` и `bitrate` | `aac` и `128k` | При ускорении применяется `atempo` |

Поля `target_aspect_ratio`, `video_settings.fps` и `video_settings.quality` в команду FFmpeg не передаются. Для другого соотношения сторон меняйте ширину и высоту.

## Форматы и повторный запуск

Скрипт выбирает MP4, AVI, MOV, MKV, WMV, FLV и WebM из верхнего уровня входной папки. Промежуточный файл имеет суффикс `.temp.mp4`. Затем скрипт переименовывает его с префиксом `short_` и исходным расширением. Для `clip.mov` имя станет `short_clip.mov`, хотя контейнер останется MP4.

Исходники сохраняются. Чтобы избежать конфликта имён в Windows, укажите пустую выходную папку. Для входных файлов с одинаковым именем и разными расширениями используйте отдельные запуски. При ошибке проверьте доступность `ffmpeg` и `ffprobe`, наличие аудиодорожки и возможность записать результат.
