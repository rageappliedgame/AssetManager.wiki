
Portable part:

`        #region IDataStorage Members`

        `IDataStorage dataStorage = DependencyService.Get<IDataStorage>();`
        `IDataArchive dataArchive = DependencyService.Get<IDataArchive>();`

        `/// <summary>`
        `/// Exists the given file.`
        `/// </summary>`
        `///`
        `/// <param name="fileId"> The file identifier to delete. </param>`
        `///`
        `/// <returns>`
        `/// true if it succeeds, false if it fails.`
        `/// </returns>`
        `public bool Exists(string fileId)`
        `{`
            `return dataStorage.Exists(fileId);`
        `}`

        `/// <summary>`
        `/// Gets the files.`
        `/// </summary>`
        `///`
        `/// <returns>`
        `/// An array of filenames.`
        `/// </returns>`
        `public String[] Files()`
        `{`
            `return dataStorage.Files();`
        `}`

        `/// <summary>`
        `/// Saves the given file.`
        `/// </summary>`
        `///`
        `/// <param name="fileId">   The file identifier to delete. </param>`
        `/// <param name="fileData"> Information describing the file. </param>`
        `public void Save(string fileId, string fileData)`
        `{`
            `dataStorage.Save(fileId, fileData);`
        `}`

        `/// <summary>`
        `/// Loads the given file.`
        `/// </summary>`
        `///`
        `/// <param name="fileId"> The file identifier to delete. </param>`
        `///`
        `/// <returns>`
        `/// A String.`
        `/// </returns>`
        `public string Load(string fileId)`
        `{`
            `return dataStorage.Load(fileId);`
        `}`

        `/// <summary>`
        `/// Deletes the given fileId.`
        `/// </summary>`
        `///`
        `/// <param name="fileId"> The file identifier to delete. </param>`
        `///`
        `/// <returns>`
        `/// true if it succeeds, false if it fails.`
        `/// </returns>`
        `public bool Delete(string fileId)`
        `{`
            `return dataStorage.Delete(fileId);`
        `}`

        `#endregion`
