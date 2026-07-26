Things to check before releasing a new version. Currently this process is fully manual and requires **A LOT OF** labor.

## Before release

- Update dependencies (Gradle, AGP, GitHub Actions, etc ...). The [Renovate PR#240](https://github.com/fcitx5-android/fcitx5-android/pull/240) should be helpful.
- Update submodules and prebuilt
- Make sure it's reproducible ([F-Droid](https://github.com/fcitx5-android/fcitx5-android/actions/workflows/fdroid.yml) Action **MUST** success)
- Sync translations (with [transifex/cli](https://github.com/transifex/cli))

    ```console
    tx --root-config ~/.config/transifex/config --config ./transifex-config.ini pull --use-git-timestamps
    ```

- Write changelog, under `app/src/main/play/release-notes/en-US/<new_version_code>.txt`. For F-Droid to display the changelog correctly, the version code **MUST** be the biggest among different ABIs, `x86_64`'s version code in this case. Then remember to change `default.txt` symlink to the latest one.
- Bump version. (example: [`8dc5135`](https://github.com/fcitx5-android/fcitx5-android/commit/8dc51356d30f1eba8c5ede9d680bd2ee8be59747))
  - Bump `project(<project> VERSION <version>)` in `CMakeLists.txt`, including `app`, all `lib`s and `plugin`s.
  - Bump `baseVersionCode` in `build-logic/convention/src/main/kotlin/Versions.kt`
- The changelog and version bump **SHOULD** be done in one commit.


## Create a new tag

- Create an **annotated tag** with message and **GPG signature**, on the "Bump \<version\>" commit. The tag name **MUST** follow semantic version.

    ```console
    tag -a -s -m "<message>" <tag_name>
    ```

- Make sure to check the tag name and message

   ```console
    git tag --list -n1
    ```

- Push the tag with the commit

    ```console
    git push --follow-tags --atomic
    ```

## Create a new release on GitHub

- [Draft a new release](https://github.com/fcitx5-android/fcitx5-android/releases/new)
- Choose the newly created tag, with "Release title" set to

    ```
    <tag_name> - <tag_message>
    ```
- Copy-paste the changelog to "Describe this release" and `@mention` appropriate contributors.
- Wait until [all CI builds](https://jenkins.fcitx-im.org/job/android/) to finish.
- Download all the APKs and `build-metadata.json`. Plugins' metadata should be renamed to `build-metadata.plugin.<name>.json`.

    <details>
    <summary>This script could be helpful</summary>

    ```bash
    #!/bin/bash

    set -e

    VERSION_NAME="0.1.0-0-g78c03d12"
    ABI_LIST=(
    arm64-v8a
    armeabi-v7a
    x86
    x86_64
    )
    PLUGIN_LIST=(
    anthy
    chewing
    hangul
    jyutping
    rime
    sayura
    thai
    unikey
    )
    NOABI_LIST=(
    clipboard_filter
    )

    function download_file {
        curl -LO --skip-existing "$1"
    }

    echo "Downloading app build-metadata"
    download_file "https://jenkins.fcitx-im.org/job/android/job/fcitx5-android/lastSuccessfulBuild/artifact/out/build-metadata.json"
    for abi in "${ABI_LIST[@]}"
    do
        echo "Downloading app ${abi}"
        download_file "https://jenkins.fcitx-im.org/job/android/job/fcitx5-android/lastSuccessfulBuild/artifact/out/org.fcitx.fcitx5.android-${VERSION_NAME}-${abi}-release.apk"
    done

    for plugin in "${PLUGIN_LIST[@]}"
    do
        echo "Downloading ${plugin} build-metadata"
        download_file "https://jenkins.fcitx-im.org/job/android/job/fcitx5-android-plugin-${plugin}/lastSuccessfulBuild/artifact/out/build-metadata.plugin.${plugin}.json"
        for abi in "${ABI_LIST[@]}"
        do
            echo "Downloading plugin ${plugin} ${abi}"
            download_file "https://jenkins.fcitx-im.org/job/android/job/fcitx5-android-plugin-${plugin}/lastSuccessfulBuild/artifact/out/org.fcitx.fcitx5.android.plugin.${plugin}-${VERSION_NAME}-${abi}-release.apk"
        done
    done

    for plugin in "${NOABI_LIST[@]}"
    do
        echo "Downloading plugin ${plugin} metadata"
        download_file "https://jenkins.fcitx-im.org/job/android/job/fcitx5-android-plugin-${plugin/_/-}/lastSuccessfulBuild/artifact/out/build-metadata.plugin.${plugin/_/-}.json"
        echo "Downloading plugin ${plugin} <noabi>"
        download_file "https://jenkins.fcitx-im.org/job/android/job/fcitx5-android-plugin-${plugin/_/-}/lastSuccessfulBuild/artifact/out/org.fcitx.fcitx5.android.plugin.${plugin}-${VERSION_NAME}-release.apk"
    done

    ```

    </details>

- Upload all the APKs and build metadata to release assets.
- Append **Download** table, **Metadata** content and **Checksum** list to "Describe this release" textfield.

    <details>

    <summary>Download table template</summary>

    Replace all `<tag>` and `<version_name>` in URLs.

    ```md
    ## Download

    |app                    |[armeabi-v7a][a1]|[arm64-v8a][a2]|[x86][a3]|[x86_64][a4]|
    |:----------------------|:----------|:--------|:--|:-----|
    |plugin.anthy           |[armeabi-v7a][b1]|[arm64-v8a][b2]|[x86][b3]|[x86_64][b4]|
    |plugin.chewing         |[armeabi-v7a][c1]|[arm64-v8a][c2]|[x86][c3]|[x86_64][c4]|
    |plugin.clipboard_filter|[any][d1]||||
    |plugin.hangul          |[armeabi-v7a][e1]|[arm64-v8a][e2]|[x86][e3]|[x86_64][e4]|
    |plugin.jyutping        |[armeabi-v7a][f1]|[arm64-v8a][f2]|[x86][f3]|[x86_64][f4]|
    |plugin.rime            |[armeabi-v7a][g1]|[arm64-v8a][g2]|[x86][g3]|[x86_64][g4]|
    |plugin.sayura          |[armeabi-v7a][h1]|[arm64-v8a][h2]|[x86][h3]|[x86_64][h4]|
    |plugin.thai            |[armeabi-v7a][i1]|[arm64-v8a][i2]|[x86][i3]|[x86_64][i4]|
    |plugin.unikey          |[armeabi-v7a][j1]|[arm64-v8a][j2]|[x86][j3]|[x86_64][j4]|

    [a1]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android-<version_name>-armeabi-v7a-release.apk
    [a2]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android-<version_name>-arm64-v8a-release.apk
    [a3]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android-<version_name>-x86-release.apk
    [a4]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android-<version_name>-x86_64-release.apk

    [b1]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.anthy-<version_name>-armeabi-v7a-release.apk
    [b2]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.anthy-<version_name>-arm64-v8a-release.apk
    [b3]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.anthy-<version_name>-x86-release.apk
    [b4]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.anthy-<version_name>-x86_64-release.apk

    [c1]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.chewing-<version_name>-armeabi-v7a-release.apk
    [c2]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.chewing-<version_name>-arm64-v8a-release.apk
    [c3]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.chewing-<version_name>-x86-release.apk
    [c4]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.chewing-<version_name>-x86_64-release.apk

    [d1]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.clipboard_filter-<version_name>-release.apk

    [e1]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.hangul-<version_name>-armeabi-v7a-release.apk
    [e2]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.hangul-<version_name>-arm64-v8a-release.apk
    [e3]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.hangul-<version_name>-x86-release.apk
    [e4]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.hangul-<version_name>-x86_64-release.apk

    [f1]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.jyutping-<version_name>-armeabi-v7a-release.apk
    [f2]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.jyutping-<version_name>-arm64-v8a-release.apk
    [f3]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.jyutping-<version_name>-x86-release.apk
    [f4]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.jyutping-<version_name>-x86_64-release.apk

    [g1]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.rime-<version_name>-armeabi-v7a-release.apk
    [g2]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.rime-<version_name>-arm64-v8a-release.apk
    [g3]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.rime-<version_name>-x86-release.apk
    [g4]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.rime-<version_name>-x86_64-release.apk

    [h1]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.sayura-<version_name>-armeabi-v7a-release.apk
    [h2]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.sayura-<version_name>-arm64-v8a-release.apk
    [h3]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.sayura-<version_name>-x86-release.apk
    [h4]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.sayura-<version_name>-x86_64-release.apk

    [i1]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.thai-<version_name>-armeabi-v7a-release.apk
    [i2]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.thai-<version_name>-arm64-v8a-release.apk
    [i3]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.thai-<version_name>-x86-release.apk
    [i4]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.thai-<version_name>-x86_64-release.apk

    [j1]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.unikey-<version_name>-armeabi-v7a-release.apk
    [j2]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.unikey-<version_name>-arm64-v8a-release.apk
    [j3]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.unikey-<version_name>-x86-release.apk
    [j4]: https://github.com/fcitx5-android/fcitx5-android/releases/download/<tag>/org.fcitx.fcitx5.android.plugin.unikey-<version_name>-x86_64-release.apk

    ```

    </details>

    <details>

    <summary>Metadata content template</summary>

    Just copy and paste all json content. It's manual, trust the process.

    ````md
    ## Metadata

    ### app

    ```json

    ```

    <details>
    <summary>

    ### plugin

    </summary>

    ### plugin.anthy

    ```json

    ```

    ### plugin.chewing

    ```json

    ```

    ### plugin.clipboard_filter

    ```json

    ```

    ### plugin.hangul

    ```json

    ```

    ### plugin.jyutping

    ```json

    ```

    ### plugin.rime

    ```json

    ```

    ### plugin.sayura

    ```json

    ```

    ### plugin.thai

    ```json

    ```

    ### plugin.unikey

    ```json

    ```

    </details>

    ````

    </details>

    <details>
    <summary>Checksum list template</summary>

    Paste the output of

    ```console
    sha256sum *.apk
    ```

    into

    ````md
    ## Checksum

    ```

    ```

    ````

    </details>
- It's done. Publish release!