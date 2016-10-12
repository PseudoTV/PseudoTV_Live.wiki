infoList = {}
            infoList['mediatype']     = type
            infoList['MPAA']          = OnNowLine['Rating']
            infoList['Genre']         = OnNowLine['Genre']
            infoList['Title']         = title
            infoList['Label']         = OnNowLine['Label']
            infoList['Studio']        = OnNowLine['Chname']
            infoList['Year']          = int(OnNowLine['Year']      or '0')
            infoList['Season']        = int(OnNowLine['Season']    or '0')
            infoList['Episode']       = int(OnNowLine['Episode']   or '0')
            infoList['playcount']     = int(OnNowLine['Playcount'] or '0')
            infoList['duration']      = OnNowLine['Duration']
            infoList['plot']          = OnNowLine['Description']
            infoList['rating']        = float(OnNowLine['Stars']) 
            infoList['tagline']       = OnNowLine['Tagline']
            listitem.setInfo('Video', infoList) 
            listitem.setProperty("Chtype"      , str(OnNowLine['Chtype']))
            listitem.setProperty("Chnum"       , str(OnNowLine['Chnum']))
            listitem.setProperty("Type"        , OnNowLine['Type'])
            listitem.setProperty("Showtitle"   , OnNowLine['Showtitle'])
            listitem.setProperty("Cleantitle"  , OnNowLine['Cleantitle'])
            listitem.setProperty("SEtitle"     , OnNowLine['SEtitle'])
            listitem.setProperty("SWtitle"     , OnNowLine['SWtitle'])
            listitem.setProperty("Managed"     , str(OnNowLine['Managed']))
            listitem.setProperty("ID"          , OnNowLine['ID'])
            listitem.setProperty("DBID"        , str(OnNowLine['DBID']))
            listitem.setProperty("EPID"        , str(OnNowLine['EPID']))
            listitem.setProperty("Mpath"       , OnNowLine['Mpath'])
            listitem.setProperty("Timestamp"   , OnNowLine['Timestamp'])
            listitem.setProperty("Mediapath"   , OnNowLine['Mediapath'])
            listitem.setProperty("isNew"       , str(OnNowLine['isNew']))
            listitem.setProperty("isManaged"   , str(OnNowLine['isManaged']))
            listitem.setProperty("isHD"        , str(OnNowLine['isHD']))
            listitem.setProperty("hasCC"       , str(OnNowLine['hasCC']))
            
            # setup infoArt
            infoArt = {}
            infoArt['poster']       = OnNowLine['poster']
            infoArt['fanart']       = OnNowLine['fanart']
            infoArt['icon']         = OnNowLine['LOGOART']  
            listitem.setArt(infoArt)  
            listitem.setProperty("LOGOART"  , OnNowLine['LOGOART'])
            listitem.setProperty("ONNOW_ART", OnNowLine['ONNOW_ART'])